<script setup>
import { ref } from 'vue'
import offerPreview from './assets/offer-reference.png'

const isSent = ref(false)
const isSending = ref(false)
const formMessage = ref('')
const formError = ref(false)

const telegramBotToken = import.meta.env.VITE_BOT_TOKEN
const telegramChatId = import.meta.env.VITE_CHAT_ID

const services = [
  {
    title: 'Web-saytlar',
    text: 'Brendni aniq sotadigan, tez yuklanadigan va mobilga mos landing va korporativ saytlar.',
    number: '01',
  },
  {
    title: 'CRM va ERP',
    text: 'Savdo, ombor, mijozlar va jamoa ishini bitta boshqaruv paneliga yig‘adigan tizimlar.',
    number: '02',
  },
  {
    title: 'Telegram botlar',
    text: 'Buyurtma, to‘lov, eslatma va mijoz bilan aloqa jarayonlarini avtomatlashtiradigan botlar.',
    number: '03',
  },
  {
    title: 'Raqamli marketing',
    text: 'Saytga trafik olib kelish, ariza yig‘ish va sotuv voronkasini tartibga solish.',
    number: '04',
  },
]

const stats = [
  { value: '27+', label: 'ishonch bildirgan mijoz' },
  { value: '7', label: 'yo‘nalishdagi yechimlar' },
  { value: '14 kun', label: 'tezkor MVP starti' },
]

const steps = [
  'Audit va maqsad',
  'Prototip va dizayn',
  'Ishlab chiqish',
  'Ishga tushirish',
]

const packages = [
  {
    name: 'Start',
    price: 'Landing',
    features: ['1 sahifali sotuvchi sayt', 'Mobil moslashuv', 'Kontakt formasi'],
  },
  {
    name: 'Business',
    price: 'CRM + Web',
    features: ['Admin panel', 'Mijozlar bazasi', 'Telegram integratsiya'],
  },
  {
    name: 'Scale',
    price: 'Avtomatlashtirish',
    features: ['ERP modullar', 'Analitika paneli', 'Marketing voronkasi'],
  },
]

const formatTelegramMessage = ({ name, phone, project }) => [
  'Yangi zayavka',
  '',
  `Ism: ${name}`,
  `Telefon: ${phone}`,
  `Xizmat turi: ${project}`,
  `Vaqt: ${new Date().toLocaleString('uz-UZ')}`,
].join('\n')

const handleSubmit = async (event) => {
  const form = event.currentTarget
  const formData = new FormData(form)
  const lead = {
    name: String(formData.get('name') ?? '').trim(),
    phone: String(formData.get('phone') ?? '').trim(),
    project: String(formData.get('project') ?? '').trim(),
  }

  isSent.value = false
  formError.value = false
  formMessage.value = ''

  if (!telegramBotToken || !telegramChatId) {
    formError.value = true
    formMessage.value = 'Telegram bot token yoki chat ID topilmadi.'
    return
  }

  isSending.value = true

  try {
    const response = await fetch(`https://api.telegram.org/bot${telegramBotToken}/sendMessage`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        chat_id: telegramChatId,
        text: formatTelegramMessage(lead),
      }),
    })

    if (!response.ok) {
      throw new Error(`Telegram API javobi: ${response.status}`)
    }

    form.reset()
    isSent.value = true
    formMessage.value = 'Ariza qabul qilindi. Tez orada bog‘lanamiz.'
  } catch (error) {
    console.error('Telegramga yuborishda xatolik:', error)
    formError.value = true
    formMessage.value = 'Ariza yuborilmadi. Iltimos, keyinroq qayta urinib ko‘ring.'
  } finally {
    isSending.value = false
  }
}
</script>

<template>
  <main class="site-shell">
    <header class="nav-bar" aria-label="Asosiy navigatsiya">
      <a class="brand" href="#top" aria-label="EDEV bosh sahifa">
        <span class="brand-mark">edev</span>
      </a>
      <nav class="nav-links" aria-label="Sahifa bo‘limlari">
        <a href="#services">Xizmatlar</a>
        <a href="#process">Jarayon</a>
        <a href="#packages">Paketlar</a>
        <a href="#contact">Aloqa</a>
      </nav>
      <a class="nav-cta" href="tel:+998936216717" aria-label="+998 93 621 67 17 raqamiga qo‘ng‘iroq qilish">
        <svg viewBox="0 0 24 24" aria-hidden="true">
          <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.86 19.86 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6A19.86 19.86 0 0 1 2.12 4.18 2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.12.91.33 1.8.63 2.65a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.43-1.2a2 2 0 0 1 2.11-.45c.85.3 1.74.51 2.65.63A2 2 0 0 1 22 16.92Z" />
        </svg>
        +998 93 621 67 17
      </a>
    </header>

    <a class="floating-call" href="tel:+998936216717" aria-label="+998 93 621 67 17 raqamiga qo‘ng‘iroq qilish">
      <svg viewBox="0 0 24 24" aria-hidden="true">
        <path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.86 19.86 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6A19.86 19.86 0 0 1 2.12 4.18 2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72c.12.91.33 1.8.63 2.65a2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.43-1.2a2 2 0 0 1 2.11-.45c.85.3 1.74.51 2.65.63A2 2 0 0 1 22 16.92Z" />
      </svg>
    </a>

    <section id="top" class="hero-section" aria-labelledby="hero-title">
      <div class="hero-backdrop" aria-hidden="true">
        <img :src="offerPreview" alt="" />
      </div>
      <div class="window-dots" aria-hidden="true">
        <span class="dot dot-red"></span>
        <span class="dot dot-yellow"></span>
        <span class="dot dot-green"></span>
      </div>

      <div class="hero-content">
        <p class="eyebrow">Sotuvchi web-saytlar va raqamli tizimlar</p>
        <h1 id="hero-title">EDEV</h1>
        <p class="hero-lead">
          Bizneslarni raqamlashtirish, avtomatlashtirish va
          <span>online rivojlantirishga</span> yordam beramiz.
        </p>
        <div class="hero-actions" aria-label="Asosiy harakatlar">
          <a class="primary-button" href="#contact">Loyihani boshlash</a>
          <a class="secondary-button" href="#services">Xizmatlarni ko‘rish</a>
        </div>
      </div>

      <div class="hero-panel" aria-label="EDEV xizmatlari paneli">
        <div class="panel-top">
          <span>Digital growth</span>
          <strong>+42%</strong>
        </div>
        <div class="metric-row">
          <span>Arizalar</span>
          <div class="metric-track">
            <span style="--width: 82%"></span>
          </div>
        </div>
        <div class="metric-row">
          <span>Avtomatlashgan jarayon</span>
          <div class="metric-track">
            <span style="--width: 68%"></span>
          </div>
        </div>
        <div class="panel-grid" aria-hidden="true">
          <span></span>
          <span></span>
          <span></span>
          <span></span>
        </div>
      </div>
    </section>

    <section class="stats-strip" aria-label="EDEV natijalari">
      <div v-for="stat in stats" :key="stat.label" class="stat-item">
        <strong>{{ stat.value }}</strong>
        <span>{{ stat.label }}</span>
      </div>
    </section>

    <section id="services" class="section services-section" aria-labelledby="services-title">
      <div class="section-heading">
        <p class="eyebrow">Xizmatlar</p>
        <h2 id="services-title">Sotuv, boshqaruv va marketing uchun tayyor raqamli yechimlar.</h2>
      </div>
      <div class="services-grid">
        <article v-for="service in services" :key="service.title" class="service-card">
          <span>{{ service.number }}</span>
          <h3>{{ service.title }}</h3>
          <p>{{ service.text }}</p>
        </article>
      </div>
    </section>

    <section class="preview-band" aria-labelledby="preview-title">
      <div class="preview-copy">
        <p class="eyebrow">Dizayn yo‘nalishi</p>
        <h2 id="preview-title">Taklifingiz ham birinchi ko‘rishda ishonch uyg‘otsin.</h2>
        <p>
          Krem fon, kuchli qora tipografika va sariq urg‘ular mijozga xabarni tez yetkazadi.
          Sayt shu uslubni interaktiv va sotuvga yo‘naltirilgan formatga olib chiqadi.
        </p>
      </div>
      <figure class="offer-frame">
        <img :src="offerPreview" alt="EDEV tijorat taklifi dizayni namunasi" />
      </figure>
    </section>

    <section id="process" class="section process-section" aria-labelledby="process-title">
      <div class="section-heading">
        <p class="eyebrow">Jarayon</p>
        <h2 id="process-title">G‘oya tartibli tizimga aylanishi uchun qisqa va aniq yo‘l.</h2>
      </div>
      <div class="timeline">
        <div v-for="(step, index) in steps" :key="step" class="timeline-item">
          <span>{{ String(index + 1).padStart(2, '0') }}</span>
          <h3>{{ step }}</h3>
        </div>
      </div>
    </section>

    <section id="packages" class="section packages-section" aria-labelledby="packages-title">
      <div class="section-heading">
        <p class="eyebrow">Paketlar</p>
        <h2 id="packages-title">Har xil bosqichdagi biznes uchun mos format.</h2>
      </div>
      <div class="packages-grid">
        <article v-for="item in packages" :key="item.name" class="package-card">
          <p>{{ item.name }}</p>
          <h3>{{ item.price }}</h3>
          <ul>
            <li v-for="feature in item.features" :key="feature">{{ feature }}</li>
          </ul>
          <a href="#contact">So‘rov yuborish</a>
        </article>
      </div>
    </section>

    <section id="contact" class="contact-section" aria-labelledby="contact-title">
      <div>
        <p class="eyebrow">Aloqa</p>
        <h2 id="contact-title">Biznesingiz uchun sotadigan sayt va avtomatlashtirish rejasini tuzamiz.</h2>
      </div>
      <form class="contact-form" aria-label="Loyiha uchun ariza" @submit.prevent="handleSubmit">
        <label>
          Ism
          <input type="text" name="name" placeholder="Ismingiz" required />
        </label>
        <label>
          Telefon
          <input type="tel" name="phone" placeholder="+998 90 123 45 67" required />
        </label>
        <fieldset class="project-field">
          <legend>Xizmat turi</legend>
          <div class="project-options">
            <label>
              <input type="radio" name="project" value="Web-sayt" checked />
              <span>Web-sayt</span>
            </label>
            <label>
              <input type="radio" name="project" value="Online magazin" />
              <span>Online magazin</span>
            </label>
            <label>
              <input type="radio" name="project" value="CRM / ERP" />
              <span>CRM / ERP</span>
            </label>
            <label>
              <input type="radio" name="project" value="Telegram bot" />
              <span>Telegram bot</span>
            </label>
            <label>
              <input type="radio" name="project" value="Google reklama" />
              <span>Google reklama</span>
            </label>
            <label>
              <input type="radio" name="project" value="QR code menu" />
              <span>QR code menu</span>
            </label>
          </div>
        </fieldset>
        <button type="submit" :disabled="isSending">
          {{ isSending ? 'Yuborilmoqda...' : isSent ? 'Yuborildi' : 'Yuborish' }}
        </button>
        <p v-if="formMessage" class="form-note" :class="{ 'is-error': formError }" aria-live="polite">
          {{ formMessage }}
        </p>
      </form>
    </section>
  </main>
</template>
