<script setup>
import html2canvas from 'html2canvas'
import { computed, ref, watch } from 'vue'
import { supabase } from './lib/supabaseClient'
import { toPng } from 'html-to-image'

const feedbackBackground = ref('')
const feedbackMessage = ref('')
const isSendingFeedback = ref(false)
const feedbackSent = ref(false)
const feedbackError = ref('')
const showFeedbackForm = ref(false)

console.log('Supabase client initialized:', Boolean(supabase))

function bubbleStyle(bubble, index) {
  const rect = sceneElement.value?.getBoundingClientRect()

  // 將泡泡的百分比位置換算成框框內的像素位置
  const bubbleX = rect ? (bubble.x / 100) * rect.width : 0
  const bubbleY = rect ? (bubble.y / 100) * rect.height : 0

  const dx = bubbleX - pointer.value.x
  const dy = bubbleY - pointer.value.y
  const distance = Math.hypot(dx, dy)

  const radius = 90
  const force = distance < radius ? (1 - distance / radius) * 12 : 0
  const angle = Math.atan2(dy, dx)

  return {
    left: `${bubble.x}%`,
    top: `${bubble.y}%`,
    '--push-x': `${Math.cos(angle) * force}px`,
    '--push-y': `${Math.sin(angle) * force}px`,
    '--float-duration': `${3.5 + (index % 4) * 0.55}s`,
    '--float-delay': `${-((index % 5) * 0.7)}s`,
  }
}

const answerMoods = [
  { A: 'cozy', B: 'curious', C: 'cozy' },
  { A: 'cozy', B: 'playful', C: 'cozy' },
  { A: 'curious', B: 'cozy', C: 'curious' },
  { A: 'cozy', B: 'playful', C: 'curious' },
  { A: 'cozy', B: 'curious', C: 'playful' },
]

const moodProfiles = {
  cozy: {
    title: '暖呼呼陪伴兔',
    description: '妳喜歡把平凡的小事，過成溫暖的回憶。',
  },
  curious: {
    title: '好奇探索兔',
    description: '妳總能在日常裡，找到值得期待的新發現。',
  },
  playful: {
    title: '調皮搗蛋兔',
    description: '妳的聖誕心情裡，藏著一點幽默和小驚喜。',
  },
}

const quizResult = computed(() => {
  const scores = {
    cozy: 0,
    curious: 0,
    playful: 0,
  }

  answers.value.forEach((answer, questionIndex) => {
    if (!answer) return

    const mood = answerMoods[questionIndex][answer]
    scores[mood]++
  })

  const highestScore = Math.max(...Object.values(scores))
  const lastAnswerMood = answerMoods[4][answers.value[4]]

  // 若同分，優先採用第 5 題選出的心情
  const winner =
    scores[lastAnswerMood] === highestScore
      ? lastAnswerMood
      : Object.keys(scores).find((mood) => scores[mood] === highestScore)

  return moodProfiles[winner]
})

const sceneElement = ref(null)
const pointer = ref({ x: -1000, y: -1000 })
function updatePointer(event) {
  const rect = sceneElement.value?.getBoundingClientRect()
  if (!rect) return

  pointer.value = {
    x: event.clientX - rect.left,
    y: event.clientY - rect.top,
  }
}

function clearPointer() {
  pointer.value = { x: -1000, y: -1000 }
}


// #region | STEP 00 - 身分驗證 Identity Verification

const screen = ref('verification')

// 驗證密碼
const VERIFICATION_PASSWORD = '19990830'

// 驗證狀態
const verificationInput = ref('')
const verificationStatus = ref('idle')

// idle    : 尚未驗證
// success : 驗證成功
// error   : 驗證失敗

function resetVerificationStatus() {
  if (verificationStatus.value !== 'success') {
    verificationStatus.value = 'idle'
  }
}

function verifyIdentity() {
  if (verificationStatus.value === 'success') return

  // 支援 YYYYMMDD 及 YYYY/MM/DD 格式
  const input = verificationInput.value
    .normalize('NFKC')
    .trim()

  const normalizedInput = input.replaceAll('/', '')

  const isValidFormat =
    /^\d{8}$/.test(input) ||
    /^\d{4}\/\d{2}\/\d{2}$/.test(input)

  if (
    isValidFormat &&
    normalizedInput === VERIFICATION_PASSWORD
  ) {
    verificationStatus.value = 'success'

    // 保留成功畫面 900ms，再進入開場頁
    setTimeout(() => {
      screen.value = 'intro'

      // 清除使用者輸入的生日資料
      verificationInput.value = ''

      window.scrollTo({
        top: 0,
        behavior: 'smooth',
      })
    }, 900)

  } else {
    verificationStatus.value = 'error'
  }
}

// #endregion

const currentIndex = ref(0)

// 猜謎頁狀態
const giftAnswer = ref('')
const giftStatus = ref('idle')
const showGiftHint = ref(false)

// 使用者輸入猜謎：若符合以下詞彙即可判定為 PASS
const acceptedGiftAnswers = new Set([
  '綠葉新包',
  '綠野行囊',
  '綠野新包',
  '綠野包包',
  '綠色包包',
  '綠色的包包',
  '綠色包',
  '綠色的包',
  '綠色水桶包',
  '綠色女包',
  '綠色手提包',
  '綠色肩背包',
  '綠色側背包',
  '綠色斜背包',
  '墨綠色包包',
  '墨綠色包',
  '墨綠色水桶包',
  '墨綠包包',
  '墨綠包',
  '墨綠水桶包',
  '橄欖綠包包',
  '橄欖綠包',
  '橄欖綠水桶包',
  '橄欖綠色包包',
  '橄欖綠色包',
  '橄欖綠色水桶包',
  '大地綠包包',
  '大地綠的包包',
  '抹茶綠包包',
  '抹茶綠水桶包',
  '深綠色包包',
  '深綠色包',
  '深綠色水桶包',
  '水桶包',
  'green bag',
  'green bucket bag',
  'olive green bag',
  'olive green bucket bag',
  'bucket bag',
  'charles & keith bucket bag',
  'chance 金屬釦水桶包',
  '金屬釦水桶包',
].map(normalizeGiftAnswer))

function normalizeGiftAnswer(value) {
  return value
    .normalize('NFKC')
    .toLowerCase()
    .replace(/[\s\p{P}]/gu, '')
    .replaceAll('绿', '綠')
    .replaceAll('橄榄', '橄欖')
}

function checkGiftAnswer() {
  if (!giftAnswer.value.trim() || giftStatus.value === 'correct') return

  const normalizedAnswer = normalizeGiftAnswer(giftAnswer.value)

  giftStatus.value = acceptedGiftAnswers.has(normalizedAnswer)
    ? 'correct'
    : 'wrong'
}

const selectedTheme = ref('pistachio')

function selectTheme(themeId) {
  selectedTheme.value = themeId
  showFeedbackForm.value = false
  feedbackError.value = ''
}

function toggleFeedbackForm() {
  const isOpening = !showFeedbackForm.value

  // 重新開啟已成功送出的提案時，清空上一筆答案
  if (isOpening && feedbackSent.value) {
    feedbackBackground.value = ''
    feedbackMessage.value = ''
    feedbackSent.value = false
  }

  showFeedbackForm.value = isOpening
  feedbackError.value = ''
}

function randomBetween(min, max) {
  return Math.random() * (max - min) + min
}

function createParticles(count, options) {
  return Array.from({ length: count }, () => ({
    left: randomBetween(2, 98),
    duration: randomBetween(options.durationMin, options.durationMax),
    delay: -randomBetween(0, options.durationMax),
    size: randomBetween(options.sizeMin, options.sizeMax),
    opacity: randomBetween(options.opacityMin, options.opacityMax),
    blur: randomBetween(options.blurMin, options.blurMax),
    sway1: randomBetween(options.swayMin, options.swayMax),
    sway2: randomBetween(options.swayMin, options.swayMax),
    sway3: randomBetween(options.swayMin, options.swayMax),
    sway4: randomBetween(options.swayMin, options.swayMax),
  }))
}

function particleStyle(particle) {
  return {
    left: `${particle.left}%`,
    '--particle-duration': `${particle.duration}s`,
    '--particle-delay': `${particle.delay}s`,
    '--particle-size': `${particle.size}px`,
    '--particle-opacity': particle.opacity,
    '--particle-blur': `${particle.blur}px`,
    '--sway-1': `${particle.sway1}px`,
    '--sway-2': `${particle.sway2}px`,
    '--sway-3': `${particle.sway3}px`,
    '--sway-4': `${particle.sway4}px`,
  }
}

const floatingHearts = ref(createParticles(42, {
  durationMin: 9,
  durationMax: 18,
  sizeMin: 12,
  sizeMax: 32,
  opacityMin: 0.35,
  opacityMax: 0.95,
  blurMin: 0,
  blurMax: 0,
  swayMin: -42,
  swayMax: 42,
}))

const romanceBokeh = ref(createParticles(36, {
  durationMin: 12,
  durationMax: 24,
  sizeMin: 8,
  sizeMax: 38,
  opacityMin: 0.12,
  opacityMax: 0.48,
  blurMin: 1,
  blurMax: 5,
  swayMin: -60,
  swayMax: 60,
}))

const floatingSnow = ref(createParticles(70, {
  durationMin: 5,
  durationMax: 13,
  sizeMin: 3,
  sizeMax: 16,
  opacityMin: 0.35,
  opacityMax: 0.95,
  blurMin: 0,
  blurMax: 2.5,
  swayMin: -18,
  swayMax: 18,
}))

const themeOptions = [
  { id: 'pistachio', name: '開心果', swatch: '#eadbc7' },
  { id: 'green', name: '大地綠', swatch: '#507955' },
  { id: 'christmas', name: '聖誕氣息', swatch: '#854047' },
  { id: 'romance', name: '浪漫節氣', swatch: '#fbf4fa' },
  { id: 'winter', name: '凜冬漫雪', swatch: '#ddf4f7' },
]



const questions = [
  {
    title: '冬天的午後，兔兔邀妳出門，妳最想……',
    options: [
      { id: 'A', text: '找間暖暖的小店，慢慢探索好吃的' },
      { id: 'B', text: '去逛逛，看看會不會遇到有趣的小東西' },
      { id: 'C', text: '散步聊天，沿路再決定要去哪裡' },
    ],
  },
  {
    title: '兔兔點了一大盤素肉炒飯，吃到一半說「有點膩了」……',
    options: [
      { id: 'A', text: '陪牠慢慢吃完，不能浪費！' },
      { id: 'B', text: '先笑牠怎麼這麼認真，然後幫牠拍照' },
      { id: 'C', text: '再找一樣小點心，換個口味繼續吃' },
    ],
  },
  {
    title: '如果一起安排一個小小的聖誕行程，妳會選……',
    options: [
      { id: 'A', text: '做一件可以帶回家的手作' },
      { id: 'B', text: '找一間想吃很久的店，好好吃一頓' },
      { id: 'C', text: '去沒去過的地方走走逛逛' },
    ],
  },
  {
    title: '聖誕兔兔要送妳一份小驚喜，妳最期待……',
    options: [
      { id: 'A', text: '一段真心寫下來的祝福' },
      { id: 'B', text: '一個可以一起玩的有趣小東西' },
      { id: 'C', text: '一份包裝神秘、拆開才知道到的神秘禮物' },
    ],
  },
  {
    title: '今天的兔兔想替妳選一種聖誕心情：',
    options: [
      { id: 'A', text: '溫溫暖暖的，慢慢享受現在' },
      { id: 'B', text: '開心的，準備收集新的探險回憶' },
      { id: 'C', text: '有點小調皮，最好可以笑出聲' },
    ],
  },
]

// 每題的答案先存在瀏覽器記憶體，之後才會接後台
const answers = ref(Array(questions.length).fill(null))

const attemptId = ref('')
const questionStartedAt = ref(0)
const isSubmitting = ref(false)
const submitError = ref('')

const currentQuestion = computed(() => questions[currentIndex.value])
const selectedAnswer = computed(() => answers.value[currentIndex.value])
const progressPercent = computed(
  () => ((currentIndex.value + 1) / questions.length) * 100,
)

const keywordTexts = [
  '挺有餘裕',
  '我是小雅',
  '偏好蔬食',
  '有趣展覽',
  '一起運動',
  '上善豆家',
  '敲敲打打',
  '麻糬貼圖',
]

const cardStyle = ref('A')
const ambientLabels = [
  '聖誕快樂',
  '我是大吉',
  '兔兔出沒',
]

const visibleAmbientLabels = computed(() => {
  const personalTexts = new Set(
    backgroundKeywords.value.map((bubble) => bubble.text.trim())
  )

  return [...new Set(ambientLabels)].filter(
    (label) => !personalTexts.has(label)
  )
})

// 兔兔框內的 12 個可用位置
const bubbleSlots = [
  { x: 22, y: 13 }, { x: 76, y: 9 },
  { x: 30, y: 29 }, { x: 82, y: 34 },
  { x: 18, y: 48 }, { x: 70, y: 44 },
  { x: 28, y: 63 }, { x: 80, y: 61 },
  { x: 20, y: 79 }, { x: 72, y: 75 },
  { x: 34, y: 91 }, { x: 78, y: 88 },
]

function shuffle(items) {
  return [...items].sort(() => Math.random() - 0.5)
}

const backgroundKeywords = ref(
  shuffle(bubbleSlots)
    .slice(0, keywordTexts.length)
    .map((slot, index) => ({
      id: `bubble-${index}`,
      text: keywordTexts[index],
      x: slot.x,
      y: slot.y,
    }))
)

let nextBubbleId = keywordTexts.length

const showKeywordEditor = ref(false)
const newKeyword = ref('')

function addKeyword() {
  const text = newKeyword.value.trim()

  if (!text) return

  if ([...text].length > 8) {
    alert('每個泡泡最多 8 個字喔')
    return
  }

  if (backgroundKeywords.value.some((bubble) => bubble.text === text)) {
    newKeyword.value = ''
    return
  }

  const usedSlots = new Set(
    backgroundKeywords.value.map((bubble) => `${bubble.x},${bubble.y}`)
  )

  const availableSlots = bubbleSlots.filter(
    (slot) => !usedSlots.has(`${slot.x},${slot.y}`)
  )

  if (availableSlots.length === 0) {
    alert('泡泡位置已滿，刪掉一個泡泡後就能再加入喔')
    return
  }

  const slot = availableSlots[Math.floor(Math.random() * availableSlots.length)]

  backgroundKeywords.value.push({
    id: `bubble-${nextBubbleId++}`,
    text,
    x: slot.x,
    y: slot.y,
  })

  newKeyword.value = ''
}

function removeKeyword(id) {
  backgroundKeywords.value = backgroundKeywords.value.filter(
    (bubble) => bubble.id !== id
  )
}

// const keywordPositions = [
//   { top: '8%', left: '3%' },
//   { top: '9%', right: '3%' },
//   { top: '31%', left: '1%' },
//   { top: '34%', right: '1%' },
//   { bottom: '28%', left: '1%' },
//   { bottom: '26%', right: '1%' },
//   { bottom: '8%', left: '6%' },
//   { bottom: '8%', right: '5%' },
// ]

function startQuiz() {
  attemptId.value = crypto.randomUUID()
  answers.value = Array(questions.length).fill(null)
  currentIndex.value = 0
  questionStartedAt.value = performance.now()
  submitError.value = ''
  screen.value = 'quiz'
}

function selectAnswer(optionId) {
  answers.value[currentIndex.value] = optionId
}

function goBack() {
  if (currentIndex.value === 0) {
    screen.value = 'intro'
    return
  }

  currentIndex.value--
  questionStartedAt.value = performance.now()
  submitError.value = ''
}

async function goNext() {
  if (!selectedAnswer.value || isSubmitting.value) return

  isSubmitting.value = true
  submitError.value = ''

  const questionNumber = currentIndex.value + 1
  const answerDuration = Math.round(
    performance.now() - questionStartedAt.value,
  )
  const requestStartedAt = performance.now()

  try {
    const { error } = await supabase.from('answer_events').insert({
      attempt_id: attemptId.value,
      question_id: questionNumber,
      selected_option_id: selectedAnswer.value,
      answer_duration_ms: answerDuration,
    })

    if (error) throw error

    const apiLatency = Math.round(performance.now() - requestStartedAt)
    console.info(`Q${questionNumber} saved (${apiLatency} ms)`)

    if (currentIndex.value === questions.length - 1) {
      screen.value = 'result'
    } else {
      currentIndex.value++
      questionStartedAt.value = performance.now()
    }
  } catch (error) {
    console.error('Answer save failed:', error)
    submitError.value = '答案暫時沒有送出，請再試一次。'
  } finally {
    isSubmitting.value = false
  }
}

async function submitBackgroundFeedback() {
  if (!feedbackBackground.value.trim() && !feedbackMessage.value.trim()) {
    feedbackError.value = '請填寫想要的背景顏色，或留下一段訊息。'
    return
  }

  isSendingFeedback.value = true
  feedbackError.value = ''

  try {
    const { error } = await supabase.functions.invoke(
      'send-background-feedback',
      {
        body: {
          color: feedbackBackground.value.trim(),
          message: feedbackMessage.value.trim(),
        },
      }
    )

    if (error) throw error

    feedbackSent.value = true
  } catch (error) {
    console.error('Feedback submission failed:', error)
    feedbackError.value = '目前送出失敗，請稍後再試一次。'
  } finally {
    isSendingFeedback.value = false
  }
}

function restartQuiz() {
  answers.value = Array(questions.length).fill(null)
  currentIndex.value = 0
  screen.value = 'intro'
}

const cardElement = ref(null)

const savedImageUrl = ref('')
const isGenerating = ref(false)
const exportError = ref('')

watch([selectedTheme, cardStyle, backgroundKeywords], () => {
  savedImageUrl.value = ''
  exportError.value = ''
}, { deep: true })

// async function  {
//   if (!cardElement.value || isGenerating.value) return

//   isGenerating.value = truegenerateCardImage()
//   exportError.value = ''

//   try {
//     savedImageUrl.value = await toPng(cardElement.value, {
//       pixelRatio: 2,
//       cacheBust: true,
//     })
//   } catch (error) {
//     console.error('Card image export failed:', error)
//     exportError.value = '圖片製作失敗，請稍後再試一次。'
//   } finally {
//     isGenerating.value = false
//   }
// }

function downloadPng(dataUrl) {
  const link = document.createElement('a')
  link.href = dataUrl
  link.download = 'christmas-bunny-card.png'
  link.style.display = 'none'
  document.body.appendChild(link)
  link.click()
  link.remove()
}

function dataUrlToFile(dataUrl) {
  const [header, base64] = dataUrl.split(',')
  const mime = header.match(/data:(.*?);base64/)?.[1] || 'image/png'
  const binary = atob(base64)
  const bytes = new Uint8Array(binary.length)

  for (let index = 0; index < binary.length; index++) {
    bytes[index] = binary.charCodeAt(index)
  }

  return new File([bytes], 'christmas-bunny-card.png', { type: mime })
}

function shareOrDownloadCard() {
  if (!savedImageUrl.value) return

  exportError.value = ''

  try {
    const file = dataUrlToFile(savedImageUrl.value)

    if (navigator.share && navigator.canShare?.({ files: [file] })) {
      navigator.share({
        files: [file],
        title: '雅文的聖誕兔兔小卡',
      }).catch((error) => {
        if (error.name === 'AbortError') return

        console.error('Card image share failed:', error)
        exportError.value = '分享失敗，請長按下方卡片圖片，選擇「儲存影像」。'
      })

      return
    }

    downloadPng(savedImageUrl.value)
  } catch (error) {
    console.error('Card image save failed:', error)
    exportError.value = '圖片儲存失敗，請長按下方卡片圖片，選擇「儲存影像」。'
  }
}

function preloadImage(url) {
  return new Promise((resolve, reject) => {
    const image = new Image()

    image.onload = () => resolve()
    image.onerror = () => reject(new Error(`圖片載入失敗：${url}`))
    image.src = url

    if (image.complete) {
      if (image.naturalWidth > 0) {
        resolve()
      } else {
        reject(new Error(`圖片載入失敗：${url}`))
      }
    }
  })
}

async function generateCardImage() {
  if (!cardElement.value || isGenerating.value) return

  isGenerating.value = true
  exportError.value = ''
  savedImageUrl.value = ''

  try {
    await document.fonts.ready

    const images = [...cardElement.value.querySelectorAll('img')]

    await Promise.all(images.map(async (image) => {
      if (!image.complete) {
        await new Promise((resolve, reject) => {
          image.addEventListener('load', resolve, { once: true })
          image.addEventListener('error', reject, { once: true })
        })
      }

      if (image.naturalWidth === 0) {
        throw new Error(`卡片圖片載入失敗：${image.currentSrc || image.src}`)
      }

      if (image.decode) {
        await image.decode()
      }
    }))

    const backgroundImage = getComputedStyle(cardElement.value).backgroundImage
    const backgroundUrls = [...backgroundImage.matchAll(/url\((["']?)(.*?)\1\)/g)]
      .map((match) => new URL(match[2], document.baseURI).href)

    await Promise.all(backgroundUrls.map(preloadImage))

    await new Promise((resolve) => {
      requestAnimationFrame(() => requestAnimationFrame(resolve))
    })

    // #region | 跨平台圖片渲染

    const isIOS =
      /iPad|iPhone|iPod/.test(navigator.userAgent) ||
      (
        navigator.platform === 'MacIntel' &&
        navigator.maxTouchPoints > 1
      )

    if (isIOS) {

      // iPhone / iPad 專用渲染引擎
      const canvas = await html2canvas(cardElement.value, {
        scale: 2,
        useCORS: true,
        allowTaint: false,
        backgroundColor: null,
        imageTimeout: 15000,
        foreignObjectRendering: false,
        logging: true,

        // 僅修改匯出圖片的 DOM
        onclone: (clonedDoc) => {

          const card = clonedDoc.querySelector('.final-card')

          if (!card) return

          // 確保主題底色正確輸出
          if (card.classList.contains('theme-romance')) {
            card.style.backgroundColor = '#fbf4fa'
          }

          if (card.classList.contains('theme-winter')) {
            card.style.backgroundColor = '#ddf4f7'
          }

          // #region | 靜態粒子背景

          const particles = card.querySelectorAll(
            '.floating-heart, .romance-bokeh, .floating-snow'
          )

          particles.forEach((particle, index) => {

            const style = particle.style

            // 停止動畫並指定可見位置
            style.setProperty('animation', 'none', 'important')
            style.setProperty('display', 'block', 'important')
            style.setProperty('transform', 'none', 'important')
            style.setProperty('filter', 'none', 'important')
            style.setProperty('box-shadow', 'none', 'important')
            style.setProperty('text-shadow', 'none', 'important')

            // 將粒子分散於卡片背景
            style.top = `${5 + ((index * 23) % 88)}%`

            // 浪漫節氣：愛心
            if (particle.classList.contains('floating-heart')) {
              style.opacity = '0.65'
              style.transform = `rotate(${index % 2 === 0 ? -12 : 12}deg)`
            }

            // 浪漫節氣：白色光點
            else if (particle.classList.contains('romance-bokeh')) {
              style.opacity = '0.45'
              style.background = '#ffffff'
              style.borderRadius = '50%'
            }

            // 凜冬漫雪：白色雪球
            else if (particle.classList.contains('floating-snow')) {
              style.opacity = '0.85'
              style.background = '#ffffff'
              style.borderRadius = '50%'
            }

          })

          // #endregion

        },

      })

      savedImageUrl.value = canvas.toDataURL('image/png')

    } else {

      // PC 維持原本的圖片渲染方式
      savedImageUrl.value = await toPng(cardElement.value, {
        pixelRatio: 2,
        cacheBust: true,
      })

    }

    // #endregion

  } catch (error) {
    console.error('Card image export failed:', error)
    exportError.value = '圖片製作失敗，請確認兔兔與卡片背景圖片已載入，再試一次。'
  } finally {
    isGenerating.value = false
  }
}

</script>

<template>
  <main class="page">
    <div class="brand">✦ CHRISTMAS BUNNY ✦</div>
    
    <!-- #region | [00] 專屬身分驗證頁面 -->

<section
  v-if="screen === 'verification'"
  class="content verification-content"
>
  <div class="verification-card">

    <!-- 鎖頭 ICON -->
    <div
      class="verification-lock"
      :class="{ unlocked: verificationStatus === 'success' }"
    >
      <svg
        width="28"
        height="28"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="1.6"
        stroke-linecap="round"
        stroke-linejoin="round"
        aria-hidden="true"
      >
        <rect x="4" y="10" width="16" height="11" rx="3" />

        <path
          v-if="verificationStatus === 'success'"
          d="M8 10V6a4 4 0 0 1 8 0"
        />

        <path
          v-else
          d="M8 10V7a4 4 0 0 1 8 0v3"
        />

        <path d="M12 14v3" />
      </svg>
    </div>

    <p class="verification-eyebrow">
      CONFIDENTIAL
    </p>

    <h1 class="verification-title">
      輸入驗證密碼
    </h1>

    <p class="verification-description">
      這是一份專屬於妳的聖誕機密文件。<br />
      請先完成身分驗證，以取得開啟權限。
    </p>

    <form
      class="verification-form"
      @submit.prevent="verifyIdentity"
    >
      <label
        class="verification-label"
        for="verification-password"
      >
        驗證密碼
      </label>

      <!-- 驗證輸入框 -->
      <div
        class="verification-input-wrap"
        :class="`is-${verificationStatus}`"
      >
        <input
          id="verification-password"
          v-model="verificationInput"
          class="verification-input"
          type="text"
          inputmode="numeric"
          autocomplete="off"
          maxlength="10"
          placeholder="請輸入出生年月日 (例如: 1958/08/29)"
          :disabled="verificationStatus === 'success'"
          :aria-invalid="verificationStatus === 'error'"
          @input="resetVerificationStatus"
        />

        <!-- 驗證成功 ICON -->
        <span
          v-if="verificationStatus === 'success'"
          class="verification-icon success-icon"
          aria-hidden="true"
        >
          ✓
        </span>

        <!-- 驗證錯誤 ICON -->
        <span
          v-else-if="verificationStatus === 'error'"
          class="verification-icon error-icon"
          aria-hidden="true"
        >
          ×
        </span>
      </div>

      <!-- 驗證結果提示 -->
      <div aria-live="polite">

        <p
          v-if="verificationStatus === 'error'"
          class="verification-feedback verification-error"
        >
          輸入錯誤，請勿盜用他人領取此機密文件；</br>
          若經查核，確認屬實會向地方戴局予以通報。
        </p>

        <p
          v-else-if="verificationStatus === 'success'"
          class="verification-feedback verification-success"
        >
          身分驗證成功，歡迎領取妳的專屬聖誕驚喜。
        </p>

      </div>

      <!-- 提交驗證 -->
      <button
        type="submit"
        class="verification-button"
        :disabled="
          !verificationInput.trim() ||
          verificationStatus === 'success'
        "
      >
        {{
          verificationStatus === 'success'
            ? '驗證成功 ✓'
            : '確認驗證 →'
        }}
      </button>
    </form>

    <p class="verification-footer">
      AUTHORIZED RECIPIENT ONLY
    </p>

  </div>
</section>

<!-- #endregion -->

    <!-- #region | [01] CHRISTMASBUNNY 開場頁 (Cover) -->
    <section v-else-if="screen === 'intro'" class="content">
      <div class="rabbit-wrap">
        <img class="rabbit" src="/rabbit.png" alt="抱著聖誕禮物的兔兔" />
      </div>

      <p class="eyebrow">A LITTLE CHRISTMAS SURPRISE</p>

      <h1>
        嗨 ~ 聖誕兔兔有一份<br />
        小任務給妳。
      </h1>

      <p class="description">
        大概花一分鐘，準備好了嗎？<br />
        沒有對錯，跟著心情選就好。
      </p>

      <button class="primary-button" @click="startQuiz">
        開始小任務 <span>→</span>
      </button>
    </section>
    <!-- #endregion -->

    <!-- #region | [02] 五題測驗頁：每次只顯示一題 -->
    <section v-else-if="screen === 'quiz'" class="content quiz-content">
      <div class="quiz-meta">
        <span>兔兔心情小測驗</span>
        <span>{{ currentIndex + 1 }} / {{ questions.length }}</span>
      </div>

      <div class="progress-track">
        <div class="progress-bar" :style="{ width: progressPercent + '%' }"></div>
      </div>

      <p class="eyebrow question-number">
        QUESTION {{ String(currentIndex + 1).padStart(2, '0') }}
      </p>

      <h1 class="question-title">{{ currentQuestion.title }}</h1>

      <div class="options">
        <button v-for="option in currentQuestion.options" :key="option.id" class="option"
          :class="{ selected: selectedAnswer === option.id }" @click="selectAnswer(option.id)">
          <span class="radio"></span>
          <span>{{ option.text }}</span>
        </button>
      </div>

      <p class="hint">沒有標準答案，選一個最像妳現在心情的就好 ♡</p>
      <p v-if="submitError" class="error-message">
        {{ submitError }}
      </p>

      <div class="navigation">
        <button class="back-button" @click="goBack">
          {{ currentIndex === 0 ? '← 回到開場' : '← 上一題' }}
        </button>

        <button class="next-button" :disabled="!selectedAnswer || isSubmitting" @click="goNext">
          {{ isSubmitting ? '送出中…' : currentIndex === questions.length - 1 ? '完成測驗' : '下一題' }} →
        </button>
      </div>
    </section>
    <!-- #endregion -->

    <!-- #region | [03] 兔兔結果頁：測驗完成，可自訂背景標籤顯示 -->
    <section v-else-if="screen === 'result'" class="content result-content">
      <p class="eyebrow result-eyebrow">測驗完成 · 兔兔出現了</p>

      <h1 class="result-title">
        妳今天是 <span>{{ quizResult.title }}</span>
      </h1>

      <p class="result-description">{{ quizResult.description }}</p>

      <div ref="sceneElement" class="bunny-scene" @pointermove="updatePointer" @pointerleave="clearPointer"
        @pointercancel="clearPointer">

        <img class="result-rabbit" src="/rabbit.png" alt="聖誕兔兔" />

        <div v-for="(bubble, index) in backgroundKeywords" :key="bubble.id" class="keyword-chip"
          :class="{ 'keyword-chip--above': bubble.y < 50 }" :style="bubbleStyle(bubble, index)">
          <span>{{ bubble.text }}</span>

          <button class="remove-keyword" type="button" :aria-label="`刪除${bubble.text}`"
            @click="removeKeyword(bubble.id)">
            ×
          </button>
        </div>

      </div>

      <button class="custom-keywords-button" type="button" @click="showKeywordEditor = !showKeywordEditor">
        {{ showKeywordEditor ? '完成編輯' : '＋ 加入自定背景文字' }}
      </button>

      <div v-if="showKeywordEditor" class="keyword-editor">
        <p class="editor-title">寫一個你想放進卡片的詞</p>

        <form class="keyword-input-row" @submit.prevent="addKeyword">
          <input v-model="newKeyword" type="text" maxlength="8" placeholder="例如：一起散步" aria-label="自定背景文字" />

          <button type="submit" :disabled="!newKeyword.trim()">
            加入
          </button>
        </form>

        <p class="editor-hint">
          最多 12 個泡泡，每個泡泡最多 8 個字。
        </p>
      </div>

      <p class="keyword-note">
        背景關鍵字可以保留預設，也可以自己添加關鍵詞
      </p>

      <button class="blessing-button" type="button" @click="screen = 'card'">
        收下兔兔祝福 🎁
      </button>

      <button class="restart-button" type="button" @click="restartQuiz">
        <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="1.8"
          stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M3 11a9 9 0 1 1 2.64 6.36" />
          <path d="M3 4v7h7" />
        </svg>
        <span>再測一次</span>
      </button>

    </section>
    <!-- #endregion -->

    <!-- #region | [04] 收下祝福後的小卡片頁：可選擇不同背景主題、下載收藏 -->
    <section v-else-if="screen === 'card'" class="content final-card-content">
      <p class="eyebrow">A CHRISTMAS NOTE FOR YOU</p>

      <section class="card-customizer">
        <p class="theme-picker-title">挑選小卡背景</p>

        <div class="theme-grid">
          <button v-for="theme in themeOptions" :key="theme.id" type="button" class="theme-option"
            :class="{ selected: selectedTheme === theme.id }" :aria-pressed="selectedTheme === theme.id"
            @click="selectTheme(theme.id)">
            <span class="theme-swatch" :style="{ backgroundColor: theme.swatch }"></span>
            <span>{{ theme.name }}</span>
          </button>

          <button type="button" class="theme-option theme-proposal-option" :class="{ selected: showFeedbackForm }"
            :aria-expanded="showFeedbackForm" @click="toggleFeedbackForm">
            <span class="theme-swatch blank-swatch">＋</span>
            <span>自訂提案</span>
          </button>
        </div>

        <form v-if="showFeedbackForm && !feedbackSent" class="feedback-form" @submit.prevent="submitBackgroundFeedback">
          <p class="feedback-form-title">想要什麼樣的背景？</p>

          <label class="feedback-field">
            最想敲碗的背景顏色
            <input v-model="feedbackBackground" maxlength="60" placeholder="例如：奶油黃、星空藍" />
          </label>

          <label class="feedback-field">
            想留下的訊息
            <textarea v-model="feedbackMessage" maxlength="500" rows="4" placeholder="想說什麼都可以寫在這裡 ♡"></textarea>
          </label>

          <p class="feedback-privacy">
            送出後，你填寫的內容會寄到 Deji 的信箱。
          </p>

          <p v-if="feedbackError" class="error-message">
            {{ feedbackError }}
          </p>

          <button class="primary-button" type="submit" :disabled="isSendingFeedback">
            {{ isSendingFeedback ? '送出中…' : '送給 Deji' }}
          </button>
        </form>

        <p v-else-if="showFeedbackForm && feedbackSent" class="feedback-success">
          收到你的提案了，謝謝你 ♡
        </p>
      </section>

      <div class="style-switch">
        <span>卡片氛圍</span>

        <button type="button" :class="{ active: cardStyle === 'A' }" :aria-pressed="cardStyle === 'A'"
          @click="cardStyle = 'A'">
          A 回憶泡泡
        </button>

        <button type="button" :class="{ active: cardStyle === 'B' }" :aria-pressed="cardStyle === 'B'"
          @click="cardStyle = 'B'">
          B 聖誕泡泡雨
        </button>
      </div>

      <!-- 最後呈現的小卡_可以選擇 A / B 樣式 -->

      <div v-if="!savedImageUrl" ref="cardElement" :class="['final-card', `theme-${selectedTheme}`]">
        <div class="card-bubble-layer" aria-hidden="true">
          <!-- A、B 都保留雅文的個人關鍵字 -->
          <span v-for="bubble in backgroundKeywords" :key="bubble.id" class="card-keyword-chip"
            :style="{ left: `${bubble.x}%`, top: `${bubble.y}%` }">
            {{ bubble.text }}
          </span>

          <!-- B 額外加入裝飾文字；重複個人關鍵字會自動略過 -->
          <template v-if="cardStyle === 'B'">
            <span v-for="(label, index) in visibleAmbientLabels" :key="`ambient-${label}`" class="card-ambient-chip"
              :class="`ambient-bubble-${index + 1}`">
              {{ label }}
            </span>
          </template>
        </div>

        <div v-if="selectedTheme === 'romance'" class="card-season-effects card-season-effects--hearts"
          aria-hidden="true">
          <span v-for="(particle, index) in romanceBokeh" :key="`bokeh-${index}`" class="romance-bokeh"
            :style="particleStyle(particle)"></span>

          <span v-for="(particle, index) in floatingHearts" :key="`heart-${index}`" class="floating-heart"
            :class="{ 'floating-heart--white': index % 4 === 0 }" :style="particleStyle(particle)">♥</span>
        </div>

        <div v-else-if="selectedTheme === 'winter'" class="card-season-effects card-season-effects--snow"
          aria-hidden="true">
          <span v-for="(particle, index) in floatingSnow" :key="`snow-${index}`" class="floating-snow"
            :style="particleStyle(particle)"></span>
        </div>

        <div class="card-text-mask" aria-hidden="true"></div>

        <p class="card-brand">✦ CHRISTMAS BUNNY ✦</p>

        <img class="card-rabbit" src="/rabbit.png" alt="聖誕兔兔" />

        <p class="card-greeting">MERRY CHRISTMAS</p>

        <h1 class="card-title">雅文，聖誕快樂！</h1>

        <p class="card-message">
          謝謝妳陪我一起吃飯、散步、運動、逛展覽，<br />
          還有一起敲敲打打做可愛戒指。<br />
          <br />
          那些看起來平常的小事，<br />
          都被我好好收進今年的回憶裡。<br />
          <br />
          希望這份小禮物，能替妳留住一點聖誕心情。<br />
          新的一年，也期待和妳一起解鎖更多有趣的小日常。
        </p>

        <p class="card-signature">— Deji ♡</p>
      </div>
      <img v-else class="card-generated-preview" :src="savedImageUrl" alt="雅文的聖誕兔兔小卡預覽" />

      <button class="blessing-button" type="button" :disabled="isGenerating"
        @click="savedImageUrl ? shareOrDownloadCard() : generateCardImage()">
        {{
          isGenerating
            ? '正在製作卡片…'
            : savedImageUrl
              ? '2.點此儲存圖片至手機'
              : '1.產生預覽畫面'
        }}
      </button>

      <p v-if="exportError" class="error-message">
        {{ exportError }}
      </p>

      <!-- 交換禮物-猜謎環節(入口) -->
      <button type="button" class="next-button gift-next-button" @click="screen = 'gift'">
        COME HERE ~ 前往最後一個任務 →
      </button>

      <button class="back-button" type="button" @click="screen = 'result'">
        ← 回到兔兔卡
      </button>
    </section>
    <!-- #endregion -->

    <!-- #region | [05] 交換禮物猜謎頁：本兔兔旅程最後一個任務 -->
    <section v-else-if="screen === 'gift'" class="content gift-content">
      <div class="gift-card">
        <p class="eyebrow">FINAL MISSION · CHRISTMAS BUNNY</p>

        <h1 class="gift-title">最後一個任務<br />交換禮物</h1>

        <p class="gift-intro">
          在拆開聖誕禮物之前，<br />
          先來猜猜看——<br />
          聖誕兔兔為妳準備的交換禮物，到底是什麼？
        </p>

        <div class="gift-secret">
          <p class="gift-secret-label">CHRISTMAS SECRET</p>
          <p class="gift-cipher">ㄌ ㄧ ㄒ ㄋ</p>
          <p class="gift-poem">
            取四季之一色，<br />
            借井邊之器形，<br />
            藏日常之所需，<br />
            伴心儀之人行。
          </p>
        </div>

        <form class="gift-form" @submit.prevent="checkGiftAnswer">
          <label for="gift-answer">請輸入妳的答案。</label>

          <div class="gift-answer-wrap" :class="giftStatus">
            <input id="gift-answer" v-model="giftAnswer" type="text" placeholder="聖誕兔兔準備了什麼？" autocomplete="off"
              :disabled="giftStatus === 'correct'" :aria-invalid="giftStatus === 'wrong'"
              @input="giftStatus = 'idle'" />

            <span v-if="giftStatus === 'wrong'" aria-hidden="true">❌</span>
            <span v-else-if="giftStatus === 'correct'" aria-hidden="true">✅</span>
          </div>

          <p v-if="giftStatus === 'wrong'" class="gift-feedback wrong" role="status">
            差一點點！再想想兔兔給的提示吧。
          </p>

          <p v-else-if="giftStatus === 'correct'" class="gift-feedback correct" role="status">
            恭喜妳，成功破解聖誕秘密！
          </p>

          <button type="submit" class="primary-button gift-submit"
            :disabled="!giftAnswer.trim() || giftStatus === 'correct'">
            {{ giftStatus === 'correct' ? '答對了！' : '輸入答案' }}
          </button>

          <button type="button" class="secondary-button gift-hint-button" :aria-expanded="showGiftHint"
            @click="showGiftHint = !showGiftHint">
            {{ showGiftHint ? '收起提示' : '偷偷看提示' }}
          </button>
        </form>

        <div v-if="showGiftHint" class="gift-hint">
          <strong>兔兔偷偷告訴妳⋯⋯</strong>
          <p>在綠野仙蹤裡，有一位漂亮的小精靈要出門約會了，她會帶什麼呢？</p>
        </div>

        <div v-if="giftStatus === 'correct'" class="gift-success" role="status">
          <p class="gift-success-title">打開禮物 88888！</p>
          <p>聖誕兔兔的秘密，現在可以揭曉啦！</p>
        </div>
      </div>

      <button class="back-button" type="button" @click="screen = 'card'">
        ← 回到小卡
      </button>
    </section>
    <!-- #endregion -->

  </main>

  <!-- #region | [footer] Copyright Deji 個人著作 -->
  <footer class="site-copyright">
    © 2026 Deji. All rights reserved.
  </footer>
  <!-- #endregion -->

</template>

<!-- CSS 設計 -->
<style scoped>
:global(*) {
  box-sizing: border-box;
}

:global(body) {
  margin: 0;
  min-width: 320px;
  display: block;
  background: #f8f5ef;
  color: #3b514a;
  font-family:
    -apple-system, BlinkMacSystemFont, "Noto Sans CJK TC",
    "PingFang TC", "Microsoft JhengHei", sans-serif;
}

:global(#app) {
  max-width: none;
  margin: 0;
  padding: 0;
}


/* #region | [00] - 身分驗證頁面 */

.verification-content {
  width: 100%;
  max-width: 440px;
  margin: 48px auto 32px;
}

/* 驗證視窗 */
.verification-card {
  width: 100%;
  padding: 30px 20px 24px;
  border: 1px solid #e8d9c2;
  border-radius: 26px;
  background: #fffaf3;
  box-shadow: 0 12px 32px rgb(106 88 69 / 8%);
  text-align: center;
  box-sizing: border-box;
}

/* 鎖頭圖示 */
.verification-lock {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 64px;
  height: 64px;
  margin: 0 auto 18px;
  border-radius: 50%;
  background: #e8eee5;
  color: #64816f;
  transition: background-color 0.25s ease,
              color 0.25s ease;
}

.verification-lock.unlocked {
  background: #dcefd8;
  color: #51834c;
}

/* 英文標題 */
.verification-eyebrow {
  margin: 0 0 10px;
  color: #829084;
  font-size: 11px;
  font-weight: 600;
  letter-spacing: 3px;
}

/* 中文標題 */
.page .verification-title {
  margin: 0 0 14px;
  color: #3b514a;
  font-size: 26px;
  font-weight: 700;
}

.verification-description {
  margin: 0 0 26px;
  color: #7e827a;
  font-size: 13px;
  line-height: 1.9;
}

/* 表單 */
.verification-form {
  display: flex;
  flex-direction: column;
  gap: 10px;
  text-align: left;
}

.verification-label {
  color: #3b514a;
  font-size: 13px;
  font-weight: 600;
}

/* 驗證輸入框 */
.verification-input-wrap {
  display: flex;
  align-items: center;
  width: 100%;
  min-height: 54px;
  padding: 0 12px;
  border: 1.5px solid #ded5c7;
  border-radius: 12px;
  background: #ffffff;
  box-sizing: border-box;

  transition:
    background-color 0.25s ease,
    border-color 0.25s ease;
}

.verification-input-wrap:focus-within {
  border-color: #64816f;
}

/* 輸入文字 */
.verification-input {
  flex: 1;
  min-width: 0;
  width: 100%;
  padding: 14px 0;
  border: none;
  outline: none;
  background: transparent;
  color: #3b514a;

  /* 防止 iPhone 點擊輸入框時自動放大 */
  font-size: 16px;
  font-family: inherit;

  box-sizing: border-box;
}

.verification-input::placeholder {
  color: #a6a39d;
  font-size: 12px;
}

/* PASS：淡綠色 */
.verification-input-wrap.is-success {
  background: #e8f3e6;
  border-color: #88a77a;
}

/* FAIL：淡紅色 */
.verification-input-wrap.is-error {
  background: #fbe7e7;
  border-color: #d39191;
}

/* 驗證結果 ICON */
.verification-icon {
  display: flex;
  flex-shrink: 0;
  align-items: center;
  justify-content: center;
  width: 22px;
  height: 22px;
  margin-left: 8px;
  border: 1.5px solid currentColor;
  border-radius: 50%;
  font-size: 15px;
  font-weight: 700;
}

.success-icon {
  color: #648b5d;
}

.error-icon {
  color: #b84b4b;
}

/* 驗證結果文字 */
.verification-feedback {
  margin: 0 0 4px;
  font-size: 12px;
  line-height: 1.8;
}

.verification-error {
  color: #b84b4b;
}

.verification-success {
  color: #51834c;
}

/* 驗證按鈕 */
.verification-button {
  width: 100%;
  min-height: 50px;
  margin-top: 6px;
  padding: 12px 18px;
  border: none;
  border-radius: 30px;
  background: #64816f;
  color: #ffffff;
  font-family: inherit;
  font-size: 16px;
  font-weight: 600;
  cursor: pointer;
  transition: opacity 0.2s ease;
  -webkit-tap-highlight-color: transparent;
}

.verification-button:disabled {
  opacity: 0.45;
  cursor: default;
}

/* 驗證視窗底部文字 */
.verification-footer {
  margin: 22px 0 0;
  color: #a49b8e;
  font-size: 9px;
  letter-spacing: 1.5px;
}

/* 手機 RWD */
@media (max-width: 380px) {

  .verification-content {
    margin-top: 30px;
  }

  .verification-card {
    padding: 24px 14px 20px;
  }

  .verification-input::placeholder {
    font-size: 10px;
  }

  .page .verification-title {
    font-size: 24px;
  }

}

/* #endregion */


/* 標題 ✦ CHRISTMAS BUNNY ✦ */
.page {
  min-height: 100vh;
  min-height: 100svh;
  padding: max(50px, env(safe-area-inset-top)) 24px 32px;
  display: flex;
  flex-direction: column;
  align-items: center;
  background:
    radial-gradient(ellipse at 50% 32%, #f0e5d8 0, transparent 38%),
    linear-gradient(180deg, #fbf8f2, #f6eee5);

  /*------ 自行選擇 的 卡片背景顏色 ------*/
  --theme-page: linear-gradient(180deg, #fbf8f2, #f6eee5);
  --theme-surface: #fffaf3;
  --theme-text: #3b514a;
  --theme-muted: #7e827a;
  --theme-accent: #64816f;
  --theme-accent-text: #ffffff;
  --theme-border: #e8d9c2;

  color: var(--theme-text);
  background: var(--theme-page);
}

/* 卡片背景顏色 -- [大地綠]  */
.page .final-card.theme-green {
  /* --theme-page: linear-gradient(180deg, #55745e, #355644); */
  --theme-surface: #749d38;
  --theme-text: #fff8e6;
  --theme-muted: #e7e2cf;
  --theme-accent: #eee5c9;
  --theme-accent-text: #385643;
  --theme-border: #c3d0b8;

  /* --card-mask-bg: rgb(255 255 255 / 32%); */
  /* 白色遮罩與透明度 */
  --card-mask-bg: #9ba67eba;
  /* 綠色遮罩與透明度 */
  --card-message-color: #fff8e6;
  /* 祝福文字顏色 */

  /* 標籤使用淺奶油底、深綠字 */
  --card-chip-bg: rgb(255 250 243 / 94%);
  --card-chip-text: #385643;
  --card-chip-border: #fff8e6;

  /* 背景圖片 */
  background-image: url('/Green-Leather.jpg');
  background-position: center;
  background-size: cover;
}

/* 卡片背景顏色 -- [聖誕氣息]  */
.page .final-card.theme-christmas {
  /* --theme-page: linear-gradient(180deg, #873c42, #612b35); */
  --theme-surface: #854047;
  --theme-text: #f8f1df;
  --theme-muted: #eaded0;
  --theme-accent: #b8c9a8;
  --theme-accent-text: #36523f;
  --theme-border: #d6b9a6;

  --card-mask-bg: rgb(255 250 243 / 85%);
  /* 白色遮罩與透明度 */
  --card-message-color: #3b514a;
  /* 祝福文字顏色 */

  /* 標籤使用淺奶油底、深紅字 */
  --card-chip-bg: rgb(255 250 243 / 94%);
  --card-chip-text: #6f3038;
  --card-chip-border: #fff8e6;

  /* 背景圖片 */
  background-image: url('/CHRISTMAS-RED.PNG');
  background-position: center;
  background-size: cover;
}

/* 卡片背景顏色 -- [浪漫節氣]  */
.page .final-card.theme-romance {
  /* --theme-page: linear-gradient(180deg, #f1e4f0, #dfc8e2); */
  --theme-surface: #fbf4fa;
  --theme-text: #49384e;
  --theme-muted: #78657d;
  --theme-accent: #8b668f;
  --theme-accent-text: #ffffff;
  --theme-border: #cfb9d2;

  --card-mask-bg: rgb(255 255 255 / 76%);
  /* 白色遮罩與透明度 */
  --card-message-color: #49384e;
  /* 祝福文字顏色 */
}

/* 卡片背景顏色 -- [凜冬漫雪]  */
.page .final-card.theme-winter {
  /* --theme-page: linear-gradient(180deg, #e8f4f8, #cfe5ef); */
  --theme-surface: #ddf4f7;
  --theme-text: #344d5b;
  --theme-muted: #687e89;
  --theme-accent: #5e8495;
  --theme-accent-text: #ffffff;
  --theme-border: #b8d2df;

  --card-mask-bg: rgb(255 255 255 / 74%);
  /* 白色遮罩與透明度 */
  --card-message-color: #344d5b;
  /* 祝福文字顏色 */
}

.page .brand,
.page h1,
.page .result-title,
.page .card-title,
.page .card-message,
.page .card-signature {
  color: var(--theme-text);
}

.page .eyebrow,
.page .description,
.page .result-description,
.page .keyword-note,
.page .card-greeting {
  color: var(--theme-muted);
}

.page .final-card,
.page .keyword-editor,
.page .feedback-form {
  color: var(--theme-text);
  background: var(--theme-surface);
  border-color: var(--theme-border);
}

.page .blessing-button,
.page .primary-button,
.page .next-button {
  color: var(--theme-accent-text);
  background: var(--theme-accent);
}

.page .result-title span {
  color: var(--theme-accent);
}

.feedback-mode {
  background: #fffdf9;
}

.theme-picker {
  margin: 18px 0;
}

.theme-picker-title {
  margin-bottom: 10px;
  color: var(--theme-muted);
  font-size: 12px;
}

.theme-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 8px;
}

.card-customizer {
  width: 100%;
  margin: 8px 0 16px;
  padding: 0 16px 16px 16px;
  border: 1px solid var(--theme-border);
  border-radius: 18px;
  background: var(--theme-surface);
}

.theme-proposal-option {
  border-style: dashed;
}

.theme-option.selected {
  outline: 2px solid var(--theme-accent);
}

.feedback-form-title {
  margin: 0;
  color: var(--theme-text);
  font-size: 14px;
}

@media (max-width: 360px) {
  .theme-grid {
    gap: 6px;
  }

  .theme-option {
    gap: 4px;
    padding: 0 6px;
    font-size: 10px;
  }
}

.theme-option {
  display: flex;
  align-items: center;
  gap: 6px;
  min-height: 38px;
  padding: 0 10px;
  border: 1px solid var(--theme-border);
  border-radius: 20px;
  background: var(--theme-surface);
  color: var(--theme-text);
  font: inherit;
  font-size: 11px;
}

.theme-swatch {
  width: 16px;
  height: 16px;
  border: 1px solid #0002;
  border-radius: 50%;
}

.blank-swatch {
  display: grid;
  place-items: center;
  color: var(--theme-muted);
  font-size: 13px;
}

.feedback-form {
  display: grid;
  gap: 14px;
  margin-top: 20px;
  padding: 18px;
  border: 1px solid var(--theme-border);
  border-radius: 18px;
}

.feedback-field {
  display: grid;
  gap: 7px;
  color: var(--theme-text);
  font-size: 12px;
  text-align: left;
}

.feedback-field input,
.feedback-field textarea {
  width: 100%;
  padding: 12px;
  border: 1px solid var(--theme-border);
  border-radius: 12px;
  background: #fffdf9;
  color: #3b514a;
  font: inherit;
  font-size: 14px;
}

.feedback-field textarea {
  resize: vertical;
}

.feedback-privacy,
.feedback-success {
  color: var(--theme-muted);
  font-size: 12px;
  line-height: 1.7;
}

/* 卡片標題 ✦ CHRISTMAS BUNNY ✦ */
.brand {
  margin-top: 8px;
  color: #6a806c;
  font-size: 11px;
  font-weight: 700;
  letter-spacing: 2px;
}

/* 開場頁的整個頁面 */
.content {
  width: min(100%, 390px);
  margin: auto 0;
  text-align: center;
}

.rabbit-wrap {
  width: 230px;
  height: 255px;
  margin: 0 auto 18px;
}

.rabbit {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.eyebrow {
  margin: 0 0 12px;
  color: #9b7568;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2px;
}

h1 {
  margin: 0;
  color: #3b514a;
  font-family: "Noto Serif CJK TC", "Songti TC", serif;
  font-size: clamp(24px, 7vw, 29px);
  font-weight: 600;
  line-height: 1.5;
}

.description {
  margin: 14px 0 24px;
  color: #7e827a;
  font-size: 13px;
  line-height: 1.9;
}

.primary-button,
.secondary-button,
.next-button {
  min-height: 52px;
  border-radius: 28px;
  font: inherit;
  font-size: 15px;
  font-weight: 700;
}

.primary-button,
.next-button {
  color: white;
  background: #64816f;
  border: 0;
}

.primary-button {
  width: 100%;
  box-shadow: 0 6px 14px #647f6d2b;
}

.primary-button span {
  margin-left: 8px;
}

.quiz-content {
  text-align: left;
}

.quiz-meta {
  display: flex;
  justify-content: space-between;
  color: #85877e;
  font-size: 11px;
}

.progress-track {
  height: 4px;
  margin: 12px 0 30px;
  overflow: hidden;
  border-radius: 4px;
  background: #e8e3d9;
}

.progress-bar {
  height: 100%;
  border-radius: inherit;
  background: #708b76;
  transition: width 180ms ease;
}

.question-number {
  margin-bottom: 10px;
}

.question-title {
  min-height: 92px;
  text-align: left;
  font-size: 23px;
}

.options {
  display: grid;
  gap: 12px;
  margin-top: 22px;
}

.option {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  min-height: 68px;
  padding: 14px 16px;
  border: 1px solid #e6e0d6;
  border-radius: 16px;
  background: #fffdf9;
  color: #4b5b53;
  font: inherit;
  font-size: 13px;
  line-height: 1.6;
  text-align: left;
}

.option.selected {
  border-color: #64816f;
  background: #f1f5ef;
}

.radio {
  width: 20px;
  height: 20px;
  flex: 0 0 20px;
  border: 1.5px solid #b7c4b5;
  border-radius: 50%;
}

.option.selected .radio {
  border: 6px solid #64816f;
}

.hint {
  margin: 24px 0;
  color: #8b8d84;
  font-size: 11px;
  text-align: center;
}

.navigation {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.back-button {
  border: 0;
  background: transparent;
  color: #8b8178;
  font: inherit;
  font-size: 12px;
  margin-top: 12px;
}

.next-button {
  padding: 0 24px;
}

.next-button:disabled {
  cursor: not-allowed;
  background: #bdc8bf;
}

.result-content {
  margin: 28px 0 24px;
  text-align: center;
}

.small-rabbit {
  width: 180px;
  height: 200px;
}

.secondary-button {
  width: 100%;
  color: #64816f;
  background: #fffaf3;
  border: 1px solid #d8dfd3;
}

.error-message {
  margin: 10px 0;
  color: #a54e52;
  font-size: 12px;
  text-align: center;
}

.result-content {
  text-align: center;
}

.result-eyebrow {
  margin-bottom: 8px;
}

.result-title {
  font-size: 23px;
}

.result-title span {
  color: #ed5792;
}

.result-description {
  margin: 5px 0 18px;
}

.bunny-scene {
  position: relative;
  width: 100%;
  height: 400px;
  overflow: hidden;
  border: 2px solid #e8d9c2;
  border-radius: 22px;
  background: #fbf6ee;
  padding-left: 12px;
  padding-right: 12px;
}

@keyframes ambient-drift {
  from {
    translate: -2px 2px;
    rotate: -3deg;
  }

  to {
    translate: 3px -6px;
    rotate: 3deg;
  }
}

@media (prefers-reduced-motion: reduce) {
  .ambient-bubbles span {
    animation: none;
  }
}

.result-rabbit {
  position: absolute;
  z-index: 1;
  top: 50%;
  left: 50%;
  width: 220px;
  height: 280px;
  object-fit: contain;
  transform: translate(-50%, -50%);
}

.keyword-chip {
  position: absolute;
  z-index: 2;
  display: flex;
  align-items: center;
  gap: 5px;
  max-width: 40%;
  padding: 7px 9px;
  border: 1px solid #e7dfd2;
  border-radius: 22px;
  background: #fffdf8;
  color: #6f8174;
  font-size: 12px;
  white-space: nowrap;

  transform: translate(calc(-50% + var(--push-x, 0px)),
      calc(-50% + var(--push-y, 0px)));
  transition: transform 180ms ease-out;

  animation: bubble-float var(--float-duration, 4s) ease-in-out infinite;
  animation-delay: var(--float-delay, 0s);
}

.custom-keywords-button {
  align-self: center;
  min-height: 42px;
  margin-top: 14px;
  padding: 0 20px;
  border: 1px solid #cbd7cc;
  border-radius: 24px;
  background: #fffdf9;
  color: #64816f;
  font: inherit;
  font-size: 13px;
}

.keyword-note {
  margin: 12px 0 14px;
  color: #9b958a;
  font-size: 10px;
}

.blessing-button {
  width: 100%;
  min-height: 52px;
  border: 0;
  border-radius: 28px;
  background: #64816f;
  color: white;
  font: inherit;
  font-size: 15px;
  font-weight: 700;
  margin-top: 16px;
}

.restart-button {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 7px;
  min-height: 42px;
  margin: 8px auto 0;
  padding: 0 16px;
  border: 0;
  background: transparent;
  color: #7e897f;
  font: inherit;
  font-size: 12px;
}

.restart-button:active {
  opacity: 0.65;
}

.keyword-editor {
  width: min(100% - 40px, 360px);
  margin: 12px auto 0;
  padding: 16px;
  border: 1px solid #e8dfd2;
  border-radius: 18px;
  background: #fffaf3;
  box-sizing: border-box;
}

.editor-title {
  margin: 0 0 10px;
  color: #718276;
  font-size: 13px;
}

.keyword-input-row {
  display: flex;
  gap: 8px;
}

.keyword-input-row input {
  min-width: 0;
  flex: 1;
  height: 42px;
  padding: 0 12px;
  border: 1px solid #e8dfd2;
  border-radius: 12px;
  background: white;
  color: #46564d;
  font: inherit;
  font-size: 14px;
}

.keyword-input-row button {
  min-width: 58px;
  padding: 0 14px;
  border: 0;
  border-radius: 12px;
  background: #718779;
  color: white;
  font: inherit;
  font-size: 13px;
}

.keyword-input-row button:disabled {
  opacity: 0.45;
}

.editor-hint {
  margin: 9px 0 0;
  color: #a49b8e;
  font-size: 11px;
}

.remove-keyword {
  flex: 0 0 auto;
  width: 16px;
  height: 16px;
  padding: 0;
  border: 0;
  border-radius: 50%;
  background: #f2eee6;
  color: #928b80;
  font: inherit;
  font-size: 12px;
  line-height: 16px;
}

.keyword-chip--above {
  background: rgb(255 253 248 / 50%);
  /* border-color: rgb(231 223 210 / 60%); */
}

@keyframes bubble-float {

  0%,
  100% {
    translate: 0 0;
  }

  50% {
    translate: 3px -7px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .keyword-chip {
    animation: none;
    translate: 0 0;
  }
}

/* 小卡樣式 */
.final-card-content {
  margin: 28px 0 24px;
}

.final-card {
  padding: 22px 18px;
  border: 2px solid #e8d9c2;
  border-radius: 22px;
  background: #fffaf3;
  box-shadow: 0 8px 24px #6a58451a;
}

/* 最底層：裝飾泡泡 */
.card-bubble-layer {
  position: absolute;
  z-index: 0;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
}

/* 中間層：用不透明底色遮住祝福文字區的標籤 */
/* 祝福文字背景遮罩 - 跨平台相容版本 */
.card-text-mask {
  position: absolute;
  z-index: 1;
  top: 52%;
  right: 4%;
  bottom: 8%;
  left: 4%;

  border-radius: 20px;
  background: var(--card-mask-bg, rgb(255 250 243 / 90%));

  /* 金色邊框 */
  border: 2px solid var(--card-mask-border, transparent);
  box-sizing: border-box;

  /* 避免 iOS Canvas 渲染異常 */
  box-shadow: none;

  pointer-events: none;
}

.final-card .card-message {
  color: var(--card-message-color, var(--theme-text));
}

/* 卡片內容在上層；愛心和雪球留在裝飾層 */
.final-card> :not(.card-bubble-layer):not(.card-text-mask):not(.card-season-effects) {
  position: relative;
  z-index: 2;
}

.style-switch {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 8px;
  margin: 0 0 12px;
  color: #7e827a;
  font-size: 12px;
}

.style-switch button {
  min-height: 34px;
  padding: 0 12px;
  border: 1px solid #d8dfd3;
  border-radius: 18px;
  background: #fffdf9;
  color: #64816f;
  font: inherit;
  font-size: 11px;
}

.style-switch button.active {
  border-color: #64816f;
  background: #64816f;
  color: white;
}

.final-card {
  position: relative;
  isolation: isolate;
  overflow: hidden;
}

/* 泡泡在卡片文字和兔兔後面，不會擋住內容 */
.card-bubble-layer {
  position: absolute;
  z-index: -1;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
}

.card-keyword-chip,
.card-ambient-chip {
  position: absolute;
  display: block;
  max-width: 42%;
  padding: 5px 8px;
  border: 1px solid var(--card-chip-border, rgb(231 223 210 / 55%));
  border-radius: 20px;
  background: var(--card-chip-bg, rgb(255 253 248 / 60%));
  color: var(--card-chip-text, #829084);
  font-size: 10px;
  white-space: nowrap;
  transform: translate(-50%, -50%);
  animation: ambient-drift 4s ease-in-out infinite alternate;
}

.card-ambient-chip {
  background: var(--card-chip-bg, rgb(255 253 248 / 48%));
  font-size: 9px;
}

/* B 的裝飾泡泡位置 */
.ambient-bubble-1 {
  top: 8%;
  left: 48%;
}

.ambient-bubble-2 {
  top: 20%;
  left: 83%;
}

.ambient-bubble-3 {
  top: 32%;
  left: 15%;
}

.ambient-bubble-4 {
  top: 43%;
  left: 87%;
}

.ambient-bubble-5 {
  top: 57%;
  left: 13%;
}

.ambient-bubble-6 {
  top: 68%;
  left: 84%;
}

.ambient-bubble-7 {
  top: 81%;
  left: 22%;
}

.ambient-bubble-8 {
  top: 91%;
  left: 67%;
}

@media (prefers-reduced-motion: reduce) {

  .card-keyword-chip,
  .card-ambient-chip {
    animation: none;
  }
}

.card-brand {
  margin: 0;
  color: var(--theme-text, #6a806c);
  font-size: 11px;
  letter-spacing: 2px;
}

.card-rabbit {
  display: block;
  width: 150px;
  height: 170px;
  margin: 12px auto 4px;
  object-fit: contain;
}

.card-greeting {
  margin: 0 0 8px;
  color: #9b7568;
  font-size: 10px;
  letter-spacing: 2px;
}

.card-title {
  font-size: 22px;
  margin-bottom: 10px;
}

.card-message {
  margin: 30px 0 16px;
  color: #6f746d;
  font-size: 12px;
  line-height: 2;
}

.card-signature {
  margin: 0;
  color: #6a806c;
  font-size: 13px;
}

/* 儲存卡片的預覽樣式 */
.save-image-panel {
  margin-top: 16px;
  color: #7e827a;
  font-size: 12px;
  line-height: 1.7;
}

.card-generated-preview {
  display: block;
  width: 100%;
  height: auto;
  margin: 0;
}

/* 卡片主題動畫 */
.card-season-effects {
  position: absolute;
  z-index: 0;
  inset: 0;
  overflow: hidden;
  pointer-events: none;
}

/* 愛心、光點與雪球的連續循環動畫 */
.floating-heart,
.romance-bokeh,
.floating-snow {
  position: absolute;
  display: block;
  top: 110%;
  opacity: 0;
  pointer-events: none;
  will-change: top, transform, opacity;
}

.floating-heart {
  color: #e879a7;
  font-size: var(--particle-size);
  text-shadow: 0 2px 8px rgb(208 70 128 / 35%);
  animation: heart-float var(--particle-duration) var(--particle-delay) ease-in-out infinite;
}

.floating-heart--white {
  color: #fff;
}

.romance-bokeh {
  width: var(--particle-size);
  height: var(--particle-size);
  border-radius: 50%;
  background: rgb(255 255 255 / 80%);
  filter: blur(var(--particle-blur));
  animation: bokeh-float var(--particle-duration) var(--particle-delay) ease-in-out infinite;
}

.floating-snow {
  width: var(--particle-size);
  height: var(--particle-size);
  top: -12%;
  border-radius: 50%;
  background: radial-gradient(circle at 35% 30%,
      #fff 0 25%,
      #f7fbff 55%,
      #d6e8f0 100%);
  filter: blur(var(--particle-blur));
  box-shadow: 0 2px 8px rgb(143 180 197 / 45%);
  animation: snow-fall var(--particle-duration) var(--particle-delay) linear infinite;
}

@keyframes heart-float {
  0% {
    top: 110%;
    opacity: 0;
    transform: translateX(0) rotate(-12deg) scale(0.7);
  }

  10% {
    opacity: var(--particle-opacity);
  }

  25% {
    top: 75%;
    transform: translateX(var(--sway-1)) rotate(10deg) scale(1);
  }

  50% {
    top: 42%;
    transform: translateX(var(--sway-2)) rotate(-8deg) scale(1.08);
  }

  75% {
    top: 10%;
    transform: translateX(var(--sway-3)) rotate(12deg) scale(0.95);
  }

  90% {
    opacity: var(--particle-opacity);
  }

  100% {
    top: -15%;
    opacity: 0;
    transform: translateX(var(--sway-4)) rotate(-10deg) scale(0.75);
  }
}

@keyframes bokeh-float {
  0% {
    top: 110%;
    opacity: 0;
    transform: translateX(0) scale(0.7);
  }

  15% {
    opacity: var(--particle-opacity);
  }

  50% {
    top: 45%;
    transform: translateX(var(--sway-2)) scale(1);
  }

  85% {
    opacity: var(--particle-opacity);
  }

  100% {
    top: -15%;
    opacity: 0;
    transform: translateX(var(--sway-4)) scale(1.2);
  }
}

@keyframes snow-fall {
  0% {
    top: -12%;
    opacity: 0;
    transform: translateX(0);
  }

  10% {
    opacity: var(--particle-opacity);
  }

  25% {
    top: 15%;
    transform: translateX(var(--sway-1));
  }

  50% {
    top: 45%;
    transform: translateX(var(--sway-2));
  }

  75% {
    top: 78%;
    transform: translateX(var(--sway-3));
  }

  90% {
    opacity: var(--particle-opacity);
  }

  100% {
    top: 112%;
    opacity: 0;
    transform: translateX(var(--sway-4));
  }
}

@media (prefers-reduced-motion: reduce) {

  .floating-heart,
  .romance-bokeh,
  .floating-snow {
    animation: none;
    display: none;
  }
}

/* 猜謎頁 CSS 設計 */
.gift-content {
  margin: 28px 0 24px;
}

.gift-card {
  width: 100%;
  padding: 24px 20px;
  border: 1px solid #d8dfd0;
  border-radius: 24px;
  background: #fffaf3;
  box-shadow: 0 10px 30px rgb(63 76 61 / 8%);
}

.gift-title {
  margin: 0 0 14px;
}

.gift-intro {
  margin: 0 0 22px;
  color: #71796f;
  font-size: 13px;
  line-height: 1.9;
}

.gift-secret {
  padding: 18px 12px;
  border: 1px dashed #aab99e;
  border-radius: 18px;
  background: #edf1e8;
}

.gift-secret-label {
  margin: 0;
  color: #64816f;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 2px;
}

.gift-cipher {
  margin: 12px 0;
  color: #3b514a;
  font-size: 30px;
  font-weight: 700;
  letter-spacing: 5px;
}

.gift-poem {
  margin: 0;
  color: #46564d;
  font-size: 14px;
  line-height: 2;
  letter-spacing: 1px;
}

.gift-form {
  display: grid;
  gap: 11px;
  margin-top: 22px;
  text-align: left;
}

.gift-form label {
  color: #46564d;
  font-size: 13px;
  font-weight: 600;
}

.gift-answer-wrap {
  display: flex;
  align-items: center;
  gap: 8px;
  min-height: 50px;
  padding: 0 13px;
  border: 1.5px solid #b8c5b0;
  border-radius: 13px;
  background: #fff;
}

.gift-answer-wrap:focus-within {
  outline: 2px solid #8da77d;
  outline-offset: 2px;
}

.gift-answer-wrap.wrong {
  border-color: #b74444;
  background: #fff4f4;
}

.gift-answer-wrap.correct {
  border-color: #43824d;
  background: #f0f8ed;
}

.gift-answer-wrap input {
  width: 100%;
  min-width: 0;
  padding: 12px 0;
  border: 0;
  outline: 0;
  background: transparent;
  color: #344737;
  font: inherit;
  font-size: 15px;
}

.gift-feedback {
  margin: 0;
  font-size: 12px;
}

.gift-feedback.wrong {
  color: #a33232;
}

.gift-feedback.correct {
  color: #326b3b;
}

.gift-submit,
.gift-hint-button {
  width: 100%;
}

.gift-hint-button {
  border: 1px solid #b8c5b0;
  background: transparent;
  color: #52664f;
}

.gift-hint,
.gift-success {
  margin-top: 16px;
  padding: 15px;
  border-radius: 14px;
  background: #edf1e8;
  color: #46564d;
  font-size: 13px;
  line-height: 1.8;
}

.gift-hint p,
.gift-success p {
  margin: 5px 0 0;
}

.gift-success {
  border: 1px solid #88a77a;
  background: #f0f8ed;
}

.gift-success-title {
  color: #3b6842;
  font-size: 20px;
  font-weight: 700;
}

.page .gift-next-button {
  position: relative;
  isolation: isolate;
  overflow: hidden;
  width: 100%;
  margin-top: 16px;
  padding: 0 20px;
  border: 0;
  color: #fff;
  font-size: 20px;
  font-weight: 700;
  background-color: #64816f;
  background-image: none;
  box-shadow: 0 8px 18px rgb(76 106 85 / 20%);
  animation: gift-color-cycle 9s linear infinite;
}

.page .gift-next-button::before {
  content: "";
  position: absolute;
  z-index: -1;
  inset: -100% -80%;
  border-radius: inherit;
  background-image: repeating-linear-gradient(135deg,
      transparent 0 22px,
      rgb(255 255 255 / 24%) 22px 48px);
  transform: translate3d(-6%, 0, 0);
  pointer-events: none;
  will-change: transform;
  animation: gift-stripe-slide 1.6s ease-in-out infinite alternate;
}

@keyframes gift-stripe-slide {
  from {
    transform: translate3d(-6%, 0, 0);
  }

  to {
    transform: translate3d(6%, 0, 0);
  }
}

@keyframes gift-color-cycle {

  0%,
  100% {
    background-color: #64816f;
  }

  25% {
    background-color: #9b3b45;
  }

  50% {
    background-color: #805b26;
  }

  75% {
    background-color: #355b44;
  }
}

@media (prefers-reduced-motion: reduce) {

  .page .gift-next-button,
  .page .gift-next-button::before {
    animation: none;
  }
}

/* 主題 -- 大地綠與聖誕紅：祝福內容面板加金色內框 */
.page .final-card.theme-green {
  --card-mask-border: #e4bd5a;
}

.page .final-card.theme-christmas {
  --card-mask-border: #e4bd5a;
}

/* Deji Copyright CSS */
.site-copyright {
  width: 100%;
  margin-top: 10px;
  margin-bottom: 10px;
  /* padding-top: 24px; */
  color: var(--theme-muted);
  font-size: 11px;
  text-align: center;
  letter-spacing: 0.5px;
}
</style>