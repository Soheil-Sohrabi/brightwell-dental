<script setup>
import { ref, computed, reactive, watch } from 'vue'

const CATS = ['All', 'Check-ups', 'Cosmetic', 'Orthodontics', 'Restorative']
const TREAT = [
  { id: 'exam', cat: 'Check-ups', name: 'New patient exam', note: 'Full exam, X-rays, treatment plan', price: 75, min: 40 },
  { id: 'check', cat: 'Check-ups', name: 'Routine check-up', note: 'Exam and oral cancer screen', price: 55, min: 20 },
  { id: 'hyg', cat: 'Check-ups', name: 'Hygienist clean', note: 'Scale, polish and airflow', price: 70, min: 30 },
  { id: 'white', cat: 'Cosmetic', name: 'Teeth whitening', note: 'Home trays and gel, two fittings', price: 295, min: 30 },
  { id: 'bond', cat: 'Cosmetic', name: 'Composite bonding', note: 'Per tooth, chips and gaps', price: 220, min: 60 },
  { id: 'veneer', cat: 'Cosmetic', name: 'Porcelain veneer', note: 'Per tooth, made in a UK lab', price: 750, min: 60 },
  { id: 'align', cat: 'Orthodontics', name: 'Clear aligners', note: 'Full course with retainers', price: 2900, min: 45 },
  { id: 'ortho', cat: 'Orthodontics', name: 'Orthodontic consultation', note: 'Scan and 3D preview of your result', price: 50, min: 30 },
  { id: 'fill', cat: 'Restorative', name: 'White filling', note: 'Tooth-coloured, small to medium', price: 120, min: 40 },
  { id: 'crown', cat: 'Restorative', name: 'Crown', note: 'Porcelain or zirconia', price: 650, min: 60 },
  { id: 'implant', cat: 'Restorative', name: 'Single implant', note: 'Implant, abutment and crown', price: 2400, min: 90 },
  { id: 'emerg', cat: 'Restorative', name: 'Emergency appointment', note: 'Pain relief and a plan, same day', price: 85, min: 30 },
]
// plan members: check-ups and hygiene included, 10% off everything else
const planPrice = t => t.cat === 'Check-ups' && t.id !== 'exam' ? 0 : Math.round(t.price * 0.9)
const TEAM = [
  { n: 'Dr Sofia Marin', r: 'Orthodontist, clear aligners', img: 'drf' },
  { n: 'Dr Hannah Wells', r: 'Cosmetic dentistry', img: 'drf2' },
  { n: 'Dr Elena Ruiz', r: 'Family and children', img: 'drf3' },
  { n: 'Mia Collins', r: 'Hygienist, airflow cleans', img: 'tablet' },
]
const LEAD = { n: 'Dr James Carter', r: 'Principal dentist, implants' }
const DENTISTS = ['First available', LEAD.n, ...TEAM.map(t => t.n)]
const TIMES = ['08:30', '09:15', '10:00', '10:45', '11:30', '13:30', '14:15', '15:00', '15:45', '16:30', '17:15']
const KEY = 'brightdental-appts'

const cat = ref('All')
const plan = ref(false)
const list = computed(() => TREAT.filter(t => cat.value === 'All' || t.cat === cat.value))
const gbp = n => n === 0 ? 'Included' : '£' + n.toLocaleString('en-GB')

const days = (() => {
  const out = [], d = new Date(); d.setHours(0, 0, 0, 0)
  for (let i = 1; out.length < 12; i++) { const x = new Date(d); x.setDate(d.getDate() + i); if (x.getDay() % 6) out.push(x) }
  return out
})()
// shortcut: busy slots derived from the date, replace with the practice's diary API when live
const busy = (d, t, who) => ((d.getDate() + TIMES.indexOf(t) * 5 + who.length) % 4) === 0

const f = reactive({ treat: 'check', who: DENTISTS[0], day: null, time: null, name: '', email: '', isNew: 'new' })
const err = ref('')
const booked = ref(null)
const mine = ref(JSON.parse(localStorage.getItem(KEY) || '[]'))
watch(() => [f.day, f.who], () => { f.time = null })

const pickTreat = id => { f.treat = id; document.getElementById('book').scrollIntoView({ behavior: 'smooth' }) }
const sel = computed(() => TREAT.find(t => t.id === f.treat))
function submit() {
  err.value = ''
  if (!f.day || !f.time) return (err.value = 'Choose a day and a time.')
  if (f.name.trim().length < 2) return (err.value = 'Add your full name.')
  if (!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(f.email)) return (err.value = 'Check your email address.')
  const b = { id: Date.now(), treat: sel.value.name, min: sel.value.min, who: f.who, iso: f.day.toISOString(), time: f.time, name: f.name.trim() }
  mine.value = [...mine.value, b]; localStorage.setItem(KEY, JSON.stringify(mine.value))
  booked.value = b; f.day = null; f.name = ''; f.email = ''
}
const cancel = id => { mine.value = mine.value.filter(b => b.id !== id); localStorage.setItem(KEY, JSON.stringify(mine.value)) }
const nice = b => new Date(b.iso).toLocaleDateString('en-GB', { weekday: 'long', day: 'numeric', month: 'long' }) + ' at ' + b.time
function ics(b) {
  const d = new Date(b.iso); const [h, m] = b.time.split(':')
  d.setHours(+h, +m); const e = new Date(d.getTime() + b.min * 60000)
  const z = x => x.toISOString().replace(/[-:]/g, '').slice(0, 15) + 'Z'
  const txt = ['BEGIN:VCALENDAR', 'VERSION:2.0', 'PRODID:-//BrightDental Care//EN', 'BEGIN:VEVENT', `UID:${b.id}@brightdental.example`, `DTSTAMP:${z(new Date())}`, `DTSTART:${z(d)}`, `DTEND:${z(e)}`, `SUMMARY:${b.treat} – BrightDental Care`, 'LOCATION:Old Town, Leamington Spa', 'END:VEVENT', 'END:VCALENDAR'].join('\r\n')
  const a = document.createElement('a'); a.href = URL.createObjectURL(new Blob([txt], { type: 'text/calendar' })); a.download = 'brightdental-appointment.ics'; a.click()
}

const FAQ = [
  ['Do you take nervous patients?', 'Most of ours are. Tell us when you book and we add 15 minutes, explain each step before we start, and agree a hand signal to stop. Sedation is available for longer treatment.'],
  ['What happens at the first visit?', 'A 40-minute exam with X-rays and a photo scan of your teeth. You leave with a written plan and the price of every item on it, with no obligation to go ahead.'],
  ['Is the BrightDental Plan worth it?', 'At £14.50 a month it covers two check-ups and two hygienist cleans a year (£250 if paid separately), plus 10% off all other treatment.'],
  ['Can I spread the cost?', 'Treatment over £500 can be paid over 6 or 12 months at 0% once you have been a patient for three months.'],
  ['What if I have toothache today?', 'Call from 8:00. We hold emergency slots every weekday morning for registered and new patients.'],
]
const menu = ref(false)
</script>

<template>
  <a href="#main" class="skip">Skip to content</a>
  <header class="nav">
    <a href="#" class="logo" aria-label="BrightDental Care home">
      <svg viewBox="0 0 32 32" width="34" height="34" aria-hidden="true"><path d="M16 7c-3-3-10-3-10 4 0 6 2 9 3 15 .5 3 3 3 3.6.3L14 20c.4-1.6 3.6-1.6 4 0l1.4 6.3c.6 2.7 3.1 2.7 3.6-.3 1-6 3-9 3-15 0-7-7-7-10-4z" fill="none" stroke="#1d5fd6" stroke-width="2.4" stroke-linejoin="round"/><path d="M11 11c1-1.5 3-1.8 4-.8" fill="none" stroke="#7fb2ff" stroke-width="2" stroke-linecap="round"/></svg>
      <span>Bright<b>Dental</b><small>Dental care</small></span>
    </a>
    <nav :class="{ open: menu }" @click="menu = false">
      <a href="#treatments">Treatments</a><a href="#team">Dentists</a><a href="#plan">Plan</a><a href="#faq">Questions</a><a href="#visit">Visit</a>
    </nav>
    <a href="#book" class="btn sm">Book online</a>
    <button class="burger" aria-label="Menu" :aria-expanded="menu" @click="menu = !menu"><i /><i /></button>
  </header>

  <main id="main">
    <section class="hero">
      <div class="wrap hero-grid">
        <div class="hero-txt">
          <h1>Family dentist in <span>Leamington Spa</span></h1>
          <p>Check-ups, hygiene, whitening and clear aligners from three dentists who explain the price before they pick up a mirror.</p>
          <div class="row">
            <a href="#book" class="btn"><svg viewBox="0 0 24 24"><rect x="3" y="5" width="18" height="16" rx="2"/><path d="M3 10h18M8 3v4M16 3v4"/></svg>Book an appointment</a>
            <a href="#treatments" class="link">See prices →</a>
          </div>
        </div>
        <div class="hero-pic">
          <img src="/img/hero.webp" alt="Smiling patient in a dental chair" width="800" height="476" fetchpriority="high" />
          <div class="badge"><b>15+</b><span>years caring for Leamington smiles</span></div>
        </div>
      </div>
      <div class="wrap hero-low">
        <div class="mini">
          <button v-for="t in ['check','white','align','emerg']" :key="t" @click="pickTreat(t)">
            <i class="ico" :data-i="t" />
            <b>{{ TREAT.find(x => x.id === t).name }}</b>
            <small>from {{ gbp(TREAT.find(x => x.id === t).price) }}</small>
          </button>
        </div>
        <div class="stats">
          <div><b>2,500+</b><span>patients</span></div>
          <div><b>4.9/5</b><span>from 380 reviews</span></div>
          <div><b>Same day</b><span>emergency slots</span></div>
        </div>
      </div>
    </section>

    <section id="treatments" class="treat wrap">
      <div class="head">
        <h2>Treatments and prices</h2>
        <label class="switch"><input type="checkbox" v-model="plan" /><span />Show BrightDental Plan prices</label>
      </div>
      <div class="chips" role="group" aria-label="Filter treatments">
        <button v-for="c in CATS" :key="c" :aria-pressed="cat === c" @click="cat = c">{{ c }}</button>
      </div>
      <TransitionGroup name="fade" tag="div" class="tlist">
        <article v-for="t in list" :key="t.id" class="tcard">
          <div><h3>{{ t.name }}</h3><p>{{ t.note }} · {{ t.min }} min</p></div>
          <div class="price">
            <s v-if="plan && planPrice(t) !== t.price">{{ gbp(t.price) }}</s>
            <b>{{ gbp(plan ? planPrice(t) : t.price) }}</b>
          </div>
          <button class="btn ghost sm" @click="pickTreat(t.id)">Book</button>
        </article>
      </TransitionGroup>
    </section>

    <section class="photos">
      <div class="wrap pgrid">
        <img src="/img/exam.webp" alt="Patient smiling during a check-up" loading="lazy" />
        <img src="/img/mirror.webp" alt="Dentist examining a laughing patient" loading="lazy" />
        <img src="/img/room.webp" alt="Treatment room with a blue dental chair" loading="lazy" />
      </div>
    </section>

    <section id="plan" class="plan">
      <div class="wrap plan-grid">
        <div>
          <h2>The BrightDental Plan, £14.50 a month</h2>
          <p>Two check-ups and two hygienist cleans a year, X-rays when you need them, and 10% off everything else. Cancel with a month's notice.</p>
          <ul>
            <li>Worth £250 a year in visits alone</li>
            <li>Children under 12 free with a parent on the plan</li>
            <li>Worldwide dental emergency cover up to £800</li>
          </ul>
          <a href="#book" class="btn light">Join at your first visit</a>
        </div>
        <img src="/img/whiten.webp" alt="Teeth before and after whitening" loading="lazy" />
      </div>
    </section>

    <section id="team" class="team wrap">
      <h2>Your dentists</h2>
      <div class="team-grid">
        <article class="lead"><img src="/img/lead.webp" alt="Dr James Carter in a treatment room" loading="lazy" width="1402" height="1122" /><div><h3>{{ LEAD.n }}</h3><p>{{ LEAD.r }}. Fifteen years in practice, two of them teaching implant surgery.</p><button class="link" @click="f.who = LEAD.n; pickTreat(f.treat)">Book with Dr Carter →</button></div></article>
        <article v-for="t in TEAM" :key="t.n" class="doc">
          <img :src="`/img/${t.img}.webp`" :alt="t.n" loading="lazy" />
          <div><h3>{{ t.n }}</h3><p>{{ t.r }}</p><button class="link" @click="f.who = t.n; pickTreat(f.treat)">Book with {{ t.n.startsWith('Dr') ? t.n.split(' ')[1] : t.n.split(' ')[0] }} →</button></div>
        </article>
      </div>
    </section>

    <section id="book" class="book wrap">
      <h2>Book an appointment</h2>
      <div v-if="booked" class="ok" role="status">
        <h3>See you then, {{ booked.name.split(' ')[0] }}.</h3>
        <p>{{ booked.treat }} with {{ booked.who === DENTISTS[0] ? 'the first available dentist' : booked.who }}, {{ nice(booked) }}. A reminder comes two days before.</p>
        <div class="row"><button class="btn" @click="ics(booked)">Add to calendar</button><button class="btn ghost" @click="booked = null">Book another</button></div>
      </div>
      <form v-else class="bform" @submit.prevent="submit" novalidate>
        <div class="col">
          <label>Treatment<select v-model="f.treat"><option v-for="t in TREAT" :key="t.id" :value="t.id">{{ t.name }} – {{ gbp(t.price) }}</option></select></label>
          <label>Dentist<select v-model="f.who"><option v-for="d in DENTISTS" :key="d">{{ d }}</option></select></label>
          <fieldset class="radio"><legend>Have you been to us before?</legend>
            <label><input type="radio" value="new" v-model="f.isNew" />New patient</label>
            <label><input type="radio" value="old" v-model="f.isNew" />Existing patient</label>
          </fieldset>
          <label>Full name<input v-model="f.name" autocomplete="name" /></label>
          <label>Email<input v-model="f.email" type="email" autocomplete="email" /></label>
        </div>
        <div class="col">
          <span class="lbl">Day</span>
          <div class="days">
            <button type="button" v-for="d in days" :key="+d" :class="{ on: f.day && +f.day === +d }" @click="f.day = d">
              <small>{{ d.toLocaleDateString('en-GB', { weekday: 'short' }) }}</small><b>{{ d.getDate() }}</b><small>{{ d.toLocaleDateString('en-GB', { month: 'short' }) }}</small>
            </button>
          </div>
          <span class="lbl">Time</span>
          <div class="times">
            <button type="button" v-for="t in TIMES" :key="t" :disabled="!f.day || busy(f.day, t, f.who)" :class="{ on: f.time === t }" @click="f.time = t">{{ t }}</button>
          </div>
          <div class="sumline">{{ sel.name }} · {{ sel.min }} min · <b>{{ gbp(sel.price) }}</b></div>
          <p v-if="err" class="err" role="alert">{{ err }}</p>
          <button class="btn full">Confirm appointment</button>
        </div>
      </form>
      <div v-if="mine.length" class="mine">
        <h3>Your appointments</h3>
        <div v-for="b in mine" :key="b.id"><span>{{ b.treat }} · {{ nice(b) }}</span><span><button @click="ics(b)">Calendar</button><button @click="cancel(b.id)">Cancel</button></span></div>
      </div>
    </section>

    <section id="faq" class="faq">
      <div class="wrap faq-grid">
        <div><h2>Questions patients ask</h2><img src="/img/xray.webp" alt="Dentist reading X-rays on a light box" loading="lazy" /></div>
        <div>
          <details v-for="([q, a], i) in FAQ" :key="q" :open="i === 0"><summary>{{ q }}</summary><p>{{ a }}</p></details>
        </div>
      </div>
    </section>

    <section id="visit" class="visit wrap">
      <div>
        <h2>Visit the practice</h2>
        <p class="addr">Old Town, Leamington Spa</p>
        <dl>
          <dt>Mon–Thu</dt><dd>8:00–19:00</dd>
          <dt>Friday</dt><dd>8:00–17:00</dd>
          <dt>Saturday</dt><dd>9:00–13:00, hygiene only</dd>
        </dl>
        <p>Step-free entrance and a ground-floor surgery. Two minutes from Leamington station.</p>
        <p><a href="mailto:hello@brightdental.example">hello@brightdental.example</a></p>
      </div>
      <img src="/img/reception.webp" alt="Practice reception and waiting area" loading="lazy" />
    </section>
  </main>

  <footer class="foot">
    <div class="wrap">
      <p>© BrightDental Care, Old Town, Leamington Spa. Prices are examples for this concept site.</p>
      <p class="cred">Design and photos: <a href="https://www.figma.com/community/file/1679802045282667967" target="_blank" rel="noopener">BrightDental Care by Babu Kazi</a> (Figma Community, CC BY 4.0). Built by <a href="https://soheilsohrabi.com">Soheil Sohrabi</a>.</p>
    </div>
  </footer>
</template>
