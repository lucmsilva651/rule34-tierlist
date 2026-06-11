<script setup>
import { computed, onMounted, reactive, ref } from 'vue'
import html2canvas from 'html2canvas'

const STORAGE_KEYS = {
  limit: 'rule34-tierlist-limit',
  cooldown: 'rule34-tierlist-cooldown',
}

const TIER_ORDER = ['S', 'A', 'B', 'C', 'D', 'F']
const LIMIT_OPTIONS = [20, 25, 30, 35, 40, 45, 50]

const API_BASE = 'https://api.rule34.xxx/index.php'
const API_KEY = '7819be9449fabb1f2473967d89ab2572d02e729c3b77fa9b673160e0e3ba71ae4d12944133ae23c21660a9ae45dd3babd4ec0b4c3134346f6498571fbbd544e6'
const USER_ID = '6366541'
const TAG_PAGE_SAMPLE_COUNT = 4
const TAG_PAGE_MAX = 40

const settings = reactive({
  limit: 20,
})
const isLoading = ref(false)
const errorMessage = ref('')
const errorDetails = ref('')
const lastLoadedAt = ref(null)
const pool = ref([])
const recentBatches = ref([])

const tiers = reactive(Object.fromEntries(TIER_ORDER.map((tier) => [tier, []])))

const totalRanked = computed(() =>
  TIER_ORDER.reduce((sum, tier) => sum + tiers[tier].length, 0)
)

const cooldownCount = computed(() => recentBatches.value.length)

function clampLimit(value) {
  const numericValue = Number(value)
  if (!Number.isFinite(numericValue)) return 20
  return Math.min(50, Math.max(20, numericValue))
}

function saveLimit() {
  localStorage.setItem(STORAGE_KEYS.limit, String(clampLimit(settings.limit)))
}

function saveCooldown() {
  localStorage.setItem(STORAGE_KEYS.cooldown, JSON.stringify(recentBatches.value))
}

function setError(message, details = '') {
  errorMessage.value = message
  errorDetails.value = details
}

function clearError() {
  errorMessage.value = ''
  errorDetails.value = ''
}

function loadPersistedState() {
  const savedLimit = localStorage.getItem(STORAGE_KEYS.limit)

  if (savedLimit) {
    const parsedLimit = Number(savedLimit)
    if (LIMIT_OPTIONS.includes(parsedLimit)) {
      settings.limit = parsedLimit
    }
  }

  const savedCooldown = localStorage.getItem(STORAGE_KEYS.cooldown)

  if (savedCooldown) {
    try {
      const parsedCooldown = JSON.parse(savedCooldown)
      recentBatches.value = Array.isArray(parsedCooldown)
        ? parsedCooldown.filter(Array.isArray).slice(-3)
        : []
    } catch {
      recentBatches.value = []
    }
  }
}

function resetBoard() {
  pool.value = []
  TIER_ORDER.forEach((tier) => {
    tiers[tier] = []
  })
}

function shuffle(items) {
  const cloned = [...items]

  for (let index = cloned.length - 1; index > 0; index -= 1) {
    const swapIndex = Math.floor(Math.random() * (index + 1))
    ;[cloned[index], cloned[swapIndex]] = [cloned[swapIndex], cloned[index]]
  }

  return cloned
}

function sortByPopularity(items) {
  return [...items].sort((left, right) => {
    if (right.count !== left.count) {
      return right.count - left.count
    }

    return left.id - right.id
  })
}

function titleCaseSegment(segment) {
  const acronymMap = {
    lol: 'LoL',
    tv: 'TV',
    id: 'ID',
    ui: 'UI',
    jpg: 'JPG',
    png: 'PNG',
  }

  return segment
    .split('-')
    .map((part) => {
      const lower = part.toLowerCase()
      if (acronymMap[lower]) return acronymMap[lower]
      if (!part) return part
      return part.charAt(0).toUpperCase() + part.slice(1).toLowerCase()
    })
    .join('-')
}

function formatCharacterName(rawName) {
  return rawName
    .replace(/_/g, ' ')
    .replace(/\(([^)]+)\)/g, (_, inner) => `(${titleCaseSegment(inner)})`)
    .replace(/\b[a-z0-9]+(?:-[a-z0-9]+)?\b/gi, (segment) =>
      titleCaseSegment(segment)
    )
}

function parseXml(xmlText) {
  const xmlDocument = new DOMParser().parseFromString(xmlText, 'application/xml')
  if (xmlDocument.querySelector('parsererror')) {
    throw new Error('The API returned malformed XML.')
  }
  return xmlDocument
}

function buildUrl(base, params) {
  const url = new URL(base)
  Object.entries(params).forEach(([key, value]) => {
    if (value !== undefined && value !== null && `${value}`.length > 0) {
      url.searchParams.set(key, value)
    }
  })
  return url.toString()
}

function getRandomPageNumbers(count, maxPage) {
  const pages = new Set()

  while (pages.size < count) {
    pages.add(Math.floor(Math.random() * maxPage) + 1)
  }

  return [...pages]
}

function parseTags(xmlText) {
  const xmlDocument = parseXml(xmlText)
  return Array.from(xmlDocument.querySelectorAll('tag')).map((element) => ({
    id: Number(element.getAttribute('id')),
    rawName: element.getAttribute('name') ?? '',
    name: formatCharacterName(element.getAttribute('name') ?? ''),
    type: Number(element.getAttribute('type') ?? 0),
    count: Number(element.getAttribute('count') ?? 0),
  }))
}

function parsePosts(xmlText) {
  const xmlDocument = parseXml(xmlText)
  return Array.from(xmlDocument.querySelectorAll('post')).map((element) => ({
    fileUrl:
      element.getAttribute('file_url') ||
      element.getAttribute('sample_url') ||
      element.getAttribute('preview_url') ||
      '',
    sampleUrl: element.getAttribute('sample_url') || '',
  }))
}

function normalizeImageUrl(imageUrl) {
  if (!imageUrl) return ''

  try {
    const url = new URL(imageUrl)
    url.search = ''
    url.hash = ''
    return url.toString()
  } catch {
    return imageUrl.split('?')[0].split('#')[0]
  }
}

function mergeCharactersByImage(characters) {
  const groupedCharacters = new Map()

  characters.forEach((character) => {
    const imageKey = normalizeImageUrl(character.imageUrl)
    if (!imageKey) {
      groupedCharacters.set(`${character.id}`, {
        ...character,
        relatedNames: [character.name],
        imageGroupSize: 1,
      })
      return
    }

    const existingCharacter = groupedCharacters.get(imageKey)

    if (!existingCharacter) {
      groupedCharacters.set(imageKey, {
        ...character,
        imageUrl: imageKey,
        relatedNames: [character.name],
        imageGroupSize: 1,
      })
      return
    }

    existingCharacter.relatedNames = Array.from(
      new Set([...existingCharacter.relatedNames, character.name])
    )
    existingCharacter.imageGroupSize += 1

    if (
      character.count > existingCharacter.count ||
      (character.count === existingCharacter.count && character.id < existingCharacter.id)
    ) {
      existingCharacter.id = character.id
      existingCharacter.rawName = character.rawName
      existingCharacter.name = character.name
      existingCharacter.type = character.type
      existingCharacter.count = character.count
      existingCharacter.imageUrl = imageKey
    }
  })

  return Array.from(groupedCharacters.values())
}

function getCooldownIds() {
  return new Set(recentBatches.value.flat())
}

async function fetchXml(url) {
  const response = await fetch(url)
  if (!response.ok) {
    throw new Error(`Request failed with status ${response.status}.`)
  }
  return response.text()
}

async function fetchTagsForPage(pageNumber) {
  const url = buildUrl(API_BASE, {
    page: 'dapi',
    s: 'tag',
    q: 'index',
    limit: '100',
    pid: String(pageNumber),
    api_key: API_KEY,
    user_id: USER_ID,
  })

  return parseTags(await fetchXml(url))
}

async function fetchRandomPreview(tagName) {
  const url = buildUrl(API_BASE, {
    page: 'dapi',
    s: 'post',
    q: 'index',
    limit: '100',
    tags: tagName,
    api_key: API_KEY,
    user_id: USER_ID,
  })

  const xmlText = await fetchXml(url)
  const posts = parsePosts(xmlText)

  if (!posts.length) {
    return ''
  }

  const pickedPost = posts[Math.floor(Math.random() * posts.length)]
  return pickedPost.fileUrl || pickedPost.sampleUrl || ''
}

function findCharacter(characterId) {
  return (
    pool.value.find((character) => character.id === characterId) ||
    TIER_ORDER.flatMap((tier) => tiers[tier]).find((character) => character.id === characterId) ||
    null
  )
}

function removeFromAllBuckets(characterId) {
  pool.value = pool.value.filter((character) => character.id !== characterId)
  TIER_ORDER.forEach((tier) => {
    tiers[tier] = tiers[tier].filter((character) => character.id !== characterId)
  })
}

function moveCharacter(character, targetTier) {
  if (!character) return
  removeFromAllBuckets(character.id)

  if (targetTier === 'pool') {
    pool.value.push(character)
    return
  }

  tiers[targetTier].push(character)
}

function insertCharacterIntoPool(character, targetCharacterId) {
  if (!character) return
  removeFromAllBuckets(character.id)

  const targetIndex = pool.value.findIndex((item) => item.id === targetCharacterId)

  if (targetIndex === -1) {
    pool.value.push(character)
    return
  }

  pool.value.splice(targetIndex, 0, character)
}

async function fetchBatch() {
  isLoading.value = true
  clearError()

  try {
    saveLimit()

    const pageNumbers = getRandomPageNumbers(TAG_PAGE_SAMPLE_COUNT, TAG_PAGE_MAX)
    const pageResults = await Promise.all(
      pageNumbers.map(async (pageNumber) => ({
        pageNumber,
        tags: await fetchTagsForPage(pageNumber),
      }))
    ).catch((error) => {
      throw new Error(
        error instanceof Error
          ? `Falha ao buscar as tags. ${error.message}`
          : 'Falha ao buscar as tags.'
      )
    })

    const tagCollections = pageResults.map((result) => result.tags)
    let allTags = Array.from(
      new Map(tagCollections.flat().map((tag) => [tag.id, tag])).values()
    ).filter((tag) => tag.type === 4)

    if (!allTags.length) {
      allTags = (await fetchTagsForPage(1).catch(() => [])).filter((tag) => tag.type === 4)
    }

    const cooldownIds = getCooldownIds()
    const availableTags = allTags.filter((tag) => !cooldownIds.has(tag.id))
    const sourceTags = availableTags.length ? availableTags : allTags
    const limit = clampLimit(settings.limit)
    const batchTags = sortByPopularity(sourceTags).slice(0, Math.min(limit, sourceTags.length))

    const characters = await Promise.all(
      batchTags.map(async (tag) => ({
        ...tag,
        imageUrl: await fetchRandomPreview(tag.rawName).catch(() => ''),
      }))
    )

    const rankedCharacters = mergeCharactersByImage(characters)
      .filter((character) => Boolean(character.imageUrl))
      .sort((left, right) => right.count - left.count)

    if (!rankedCharacters.length) {
      throw new Error('Nenhum personagem com imagem válida foi encontrado nesta batch.')
    }

    resetBoard()
    pool.value = rankedCharacters
    recentBatches.value = [...recentBatches.value, rankedCharacters.map((character) => character.id)].slice(-3)
    saveCooldown()
    lastLoadedAt.value = new Date()
  } catch (error) {
    setError(
      'Algo deu errado ao carregar os dados.',
      error instanceof Error ? error.message : 'Erro inesperado ao carregar a API.'
    )
  } finally {
    isLoading.value = false
  }
}

function onDragStart(characterId, event) {
  event.dataTransfer?.setData('text/plain', String(characterId))
  if (event.dataTransfer?.effectAllowed !== undefined) {
    event.dataTransfer.effectAllowed = 'move'
  }
}

function onDrop(targetTier, event) {
  const characterId = Number(event.dataTransfer?.getData('text/plain'))
  if (!Number.isFinite(characterId)) return
  moveCharacter(findCharacter(characterId), targetTier)
}

function onPoolCardDrop(targetCharacterId, event) {
  const characterId = Number(event.dataTransfer?.getData('text/plain'))
  if (!Number.isFinite(characterId)) return

  event.stopPropagation()

  if (characterId === targetCharacterId) return

  insertCharacterIntoPool(findCharacter(characterId), targetCharacterId)
}

function onPoolDrop(event) {
  const characterId = Number(event.dataTransfer?.getData('text/plain'))
  if (!Number.isFinite(characterId)) return

  moveCharacter(findCharacter(characterId), 'pool')
}

function refreshBatch() {
  fetchBatch()
}

async function saveAsImage() {
  const element = document.getElementById('tier-board-capture')
  if (!element) return
  
  try {
    const canvas = await html2canvas(element, { useCORS: true, backgroundColor: '#ececec' })
    const url = canvas.toDataURL('image/png')
    const link = document.createElement('a')
    link.download = 'tierlist.png'
    link.href = url
    link.click()
  } catch (error) {
    setError(
      'Não foi possível salvar a imagem.',
      error instanceof Error ? error.message : 'Erro inesperado ao exportar o board.'
    )
    console.error('Failed to capture tier list:', error)
  }
}

onMounted(() => {
  loadPersistedState()
  fetchBatch()
})
</script>

<template>
  <main class="app-shell">
    <section class="toolbar panel">
      <div class="toolbar-left">
        <div>
          <p class="eyebrow">www.lucmsilva.com</p>
          <h1>R34 Tierlist</h1>
        </div>
      </div>

      <div class="toolbar-right">
        <label class="limit-field" for="limit">
          <span>Batch size</span>
          <select id="limit" v-model="settings.limit">
            <option v-for="option in LIMIT_OPTIONS" :key="option" :value="option">
              {{ option }}
            </option>
          </select>
        </label>

        <button class="primary" type="button" :disabled="isLoading" @click="fetchBatch">
          {{ isLoading ? 'Loading...' : 'Load batch' }}
        </button>
        <button class="secondary" type="button" :disabled="isLoading" @click="refreshBatch">
          Refresh
        </button>
        <button class="secondary" type="button" @click="saveAsImage">
          Save as Image
        </button>
      </div>
    </section>

    <p v-if="errorMessage" class="panel notice error">{{ errorMessage }}</p>
    <p v-if="errorDetails" class="panel notice notice-details">{{ errorDetails }}</p>
    <p v-else-if="isLoading" class="panel notice">Fetching characters and previews from the API.</p>
    <p v-else class="panel notice">Drag cards into tiers or back into the unranked list. The batch size is saved locally.</p>

    <section class="board-layout">
      <section class="panel tier-board">
        <div class="section-heading">
          <div>
            <p class="eyebrow">Tier board</p>
            <h2>Rank the current batch</h2>
          </div>
          <p class="section-meta">Drop a card onto S through F, or send it back to the pool.</p>
        </div>

        <div id="tier-board-capture" class="tiers-wrapper">
          <div
            v-for="tier in TIER_ORDER"
            :key="tier"
            class="tier-row"
            @dragover.prevent
            @drop="onDrop(tier, $event)"
          >
          <div class="tier-label" :data-tier="tier">{{ tier }}</div>

          <div class="tier-dropzone">
            <article
              v-for="character in tiers[tier]"
              :key="character.id"
              class="character-card"
              draggable="true"
              @dragstart="onDragStart(character.id, $event)"
            >
              <div class="card-image-wrap" :title="character.name">
                <img
                  v-if="character.imageUrl"
                  :src="character.imageUrl"
                  :alt="character.name"
                  loading="lazy"
                />
                <div v-else class="card-placeholder">
                  <span>{{ character.name.slice(0, 1) }}</span>
                </div>
              </div>

              <div class="card-body">
                <div class="card-title-row">
                  <h3>{{ character.name }}</h3>
                  <span class="count-pill">#{{ character.id }}</span>
                </div>
                <p v-if="character.imageGroupSize > 1" class="card-subtitle">
                  Same image as {{ character.relatedNames.slice(1).join(', ') }}
                </p>
                
              </div>
            </article>

            <p v-if="!tiers[tier].length" class="empty-state">Drop characters here.</p>
          </div>
        </div>
        </div>
      </section>

      <aside class="panel pool-panel">
        <div class="section-heading">
          <div>
            <p class="eyebrow">Pool</p>
            <h2>Unranked</h2>
          </div>
          <p class="section-meta">These characters are held out of the last 3 batches.</p>
        </div>

        <div class="pool-grid">
          <article
            v-for="character in pool"
            :key="character.id"
            class="character-card pool-card"
            draggable="true"
            @dragover.prevent
            @drop="onPoolCardDrop(character.id, $event)"
            @dragstart="onDragStart(character.id, $event)"
          >
            <div class="card-image-wrap" :title="character.name">
              <img
                :src="character.imageUrl"
                :alt="character.name"
                loading="lazy"
              />
            </div>

            <div class="card-body">
              <div class="card-title-row">
                <h3>{{ character.name }}</h3>
                <span class="count-pill">#{{ character.id }}</span>
              </div>
              <p v-if="character.imageGroupSize > 1" class="card-subtitle">
                Same image as {{ character.relatedNames.slice(1).join(', ') }}
              </p>
            </div>
          </article>

          <p v-if="!pool.length && !isLoading" class="empty-state">Hit load batch to fetch characters.</p>
        </div>

        <div class="pool-dropzone" @dragover.prevent @drop="onPoolDrop">
          <span v-if="pool.length" class="pool-drop-hint">Drop here to add to the end of the unranked list.</span>
          <span v-else class="pool-drop-hint">Drop here to restore a card to the unranked list.</span>
        </div>
      </aside>
    </section>

    <footer class="panel footer-note">
      <span v-if="lastLoadedAt">Last refreshed {{ lastLoadedAt.toLocaleString() }}</span>
      <span v-else>Nothing loaded yet.</span>
      <span>Character-only tags are parsed from tag type 4.</span>
    </footer>
  </main>
</template>
