<!DOCTYPE html>
<html lang="nl">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover"/>
  <meta name="apple-mobile-web-app-capable" content="yes"/>
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"/>
  <meta name="apple-mobile-web-app-title" content="Dylan"/>
  <title>Voor Dylan 🤍</title>
  <link rel="preconnect" href="https://fonts.googleapis.com"/>
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    :root {
      --bg: #0f0f0f;
      --bg2: #161616;
      --bg3: #1e1e1e;
      --border: rgba(255,255,255,0.07);
      --border2: rgba(255,255,255,0.12);
      --gold: #c9a96e;
      --gold-light: #e8d5b0;
      --gold-dim: rgba(201,169,110,0.15);
      --white: #ffffff;
      --text: #e8e4de;
      --text-mid: #a09890;
      --text-dim: #5a5550;
      --warm: #d4a574;
    }
    html { background: var(--bg); }
    body {
      background: var(--bg);
      font-family: 'DM Sans', sans-serif;
      color: var(--text);
      -webkit-font-smoothing: antialiased;
      min-height: 100vh;
      min-height: 100dvh;
    }
    #root { min-height: 100vh; min-height: 100dvh; }

    @keyframes fadeUp   { from { opacity:0; transform:translateY(16px) } to { opacity:1; transform:translateY(0) } }
    @keyframes fadeIn   { from { opacity:0 } to { opacity:1 } }
    @keyframes pulse    { 0%,100% { opacity:0.6 } 50% { opacity:1 } }
    @keyframes shimmer  { 0% { background-position: -200% center } 100% { background-position: 200% center } }
    @keyframes bloom    { from { transform:scale(0.85); opacity:0 } to { transform:scale(1); opacity:1 } }

    textarea {
      resize: none;
      font-family: 'DM Sans', sans-serif;
      background: transparent;
      border: none;
      outline: none;
      color: var(--text);
      width: 100%;
      line-height: 1.7;
    }
    textarea::placeholder { color: var(--text-dim); }

    input[type=range] {
      -webkit-appearance: none;
      width: 100%;
      height: 4px;
      border-radius: 2px;
      background: var(--bg3);
      outline: none;
    }
    input[type=range]::-webkit-slider-thumb {
      -webkit-appearance: none;
      width: 20px; height: 20px;
      border-radius: 50%;
      background: var(--gold);
      cursor: pointer;
      box-shadow: 0 0 8px rgba(201,169,110,0.4);
    }

    ::-webkit-scrollbar { width: 0; }
  </style>
</head>
<body>
<div id="root"></div>

<script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
<script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

<script type="text/babel">
const { useState, useEffect, useRef } = React;

const QUOTES = [
  { text: "Het leven beloont niet degene die het minst valt, maar degene die het vaakst opstaat." },
  { text: "Jij bent niet de storm. Jij bent degene die er doorheen loopt." },
  { text: "Kracht groeit niet uit wat je kunt. Ze groeit uit het overwinnen van wat je dacht dat je niet kon." },
  { text: "Soms is rustig zijn de moedigste keuze." },
  { text: "Je hoeft niet elke dag perfect te zijn. Je hoeft alleen maar verder te gaan." },
  { text: "Het mooiste licht schijnt het helderst na de donkerste nacht." },
  { text: "Wie je bent op je moeilijkste dag — dat is wie je echt bent." },
  { text: "Vertrouw op het proces. Vertrouw op jezelf. Vertrouw op het leven." },
  { text: "Niet elke dag zal geweldig zijn. Maar er zit iets goeds in elke dag." },
  { text: "Je energie is een cadeau. Geef het alleen aan mensen die het verdienen." },
  { text: "Stilte is soms het antwoord. Rust is soms de weg." },
  { text: "De boom die het langzaamst groeit, heeft de diepste wortels." },
  { text: "Wees zacht voor jezelf. Je doet het beter dan je denkt." },
  { text: "Succes is niet een bestemming. Het is hoe je elke dag leeft." },
  { text: "Je impact is groter dan je ooit zal beseffen." },
  { text: "Moeilijke tijden bouwen mensen die anderen nooit kunnen worden." },
  { text: "Jouw aanwezigheid is al een verschil." },
  { text: "Groei is niet altijd zichtbaar. Maar het gebeurt altijd." },
  { text: "Echt sterk zijn betekent ook kwetsbaarheid durven tonen." },
  { text: "Elke dag dat je verder gaat, bewijst je iets aan jezelf." },
  { text: "Wat je zaait in stilte, oogst je in kracht." },
  { text: "Mensen onthouden hoe je hen liet voelen. Jij laat hen voelen dat ze ertoe doen." },
  { text: "Jij bent het bewijs dat het mogelijk is." },
  { text: "Begin vandaag. Niet perfect. Gewoon beginnen." },
  { text: "Je hebt al zoveel overleefd waarvan je dacht dat je het niet zou overleven." },
  { text: "De mooiste verhalen worden geschreven door mensen die niet opgaven." },
  { text: "Rust is geen zwakte. Rust is strategie." },
  { text: "Jouw verhaal is nog niet af." },
  { text: "Zorg goed voor jezelf. Jij bent ook iemands favoriete mens." },
  { text: "Elke kleine stap telt. Elke dag telt." },
  { text: "Licht schijnt altijd het hardst vanuit gebarsten plekken. — Rumi" },
];

function getDayQuote() {
  const day = Math.floor(Date.now() / 86400000);
  return QUOTES[day % QUOTES.length];
}

const load = (k, fb) => { try { const v = localStorage.getItem(k); return v ? JSON.parse(v) : fb; } catch { return fb; } };
const save = (k, v) => { try { localStorage.setItem(k, JSON.stringify(v)); } catch {} };
function todayKey() { return new Date().toISOString().slice(0,10); }

function Onboarding({ onDone }) {
  const [step, setStep] = useState(0);
  const [waarom, setWaarom] = useState('');
  const [naam, setNaam] = useState('');

  const steps = [
    {
      component: (
        <div style={{animation:'bloom 0.6s ease both'}}>
          <div style={{fontSize:48,marginBottom:24,textAlign:'center'}}>🤍</div>
          <h1 style={{fontFamily:"'Cormorant Garamond',serif",fontSize:32,fontWeight:300,color:'#fff',lineHeight:1.2,marginBottom:16,textAlign:'center',letterSpacing:'-0.5px'}}>
            Dit is voor jou,<br/><em>Dylan.</em>
          </h1>
          <p style={{color:'var(--text-mid)',fontSize:14,lineHeight:1.8,textAlign:'center',marginBottom:32}}>
            Een plek voor jou alleen. Om bij te landen, te reflecteren en jezelf te herinneren wie je bent — ook op de moeilijke dagen.
          </p>
          <button style={bs.btnGold} onClick={()=>setStep(1)}>Ik ben er klaar voor →</button>
        </div>
      )
    },
    {
      component: (
        <div style={{animation:'fadeUp 0.4s ease both'}}>
          <div style={{fontSize:32,marginBottom:16}}>✍️</div>
          <h2 style={{fontFamily:"'Cormorant Garamond',serif",fontSize:24,fontWeight:400,color:'#fff',marginBottom:8}}>Hoe noem je jezelf het liefst?</h2>
          <p style={{color:'var(--text-mid)',fontSize:13,marginBottom:24,lineHeight:1.6}}>Dit is jouw persoonlijke ruimte. Hoe wil je hier aangesproken worden?</p>
          <input
            style={{...bs.input, marginBottom:24}}
            placeholder="Dylan, Flup, Bossbuddy, ..."
            value={naam}
            onChange={e=>setNaam(e.target.value)}
            onKeyDown={e=>e.key==='Enter'&&naam.trim()&&setStep(2)}
          />
          <button style={{...bs.btnGold, opacity: naam.trim()?1:0.4}} onClick={()=>naam.trim()&&setStep(2)}>Volgende →</button>
        </div>
      )
    },
    {
      component: (
        <div style={{animation:'fadeUp 0.4s ease both'}}>
          <div style={{fontSize:32,marginBottom:16}}>🔥</div>
          <h2 style={{fontFamily:"'Cormorant Garamond',serif",fontSize:24,fontWeight:400,color:'#fff',marginBottom:8}}>Jouw waarom.</h2>
          <p style={{color:'var(--text-mid)',fontSize:13,marginBottom:8,lineHeight:1.6}}>
            Waarom doe je wat je doet? Wat drijft je? Schrijf het hier neer — voor jezelf. Dit lees je terug als je het nodig hebt.
          </p>
          <p style={{color:'var(--text-dim)',fontSize:12,marginBottom:20,fontStyle:'italic'}}>Er is geen goed of fout antwoord.</p>
          <div style={{background:'var(--bg3)',borderRadius:14,padding:'14px 16px',marginBottom:24,border:'1px solid var(--border2)',minHeight:120}}>
            <textarea
              rows={5}
              placeholder={"Ik doe dit omdat...\nIk sta elke dag op voor...\nWat me drijft is..."}
              value={waarom}
              onChange={e=>setWaarom(e.target.value)}
              style={{fontSize:14}}
            />
          </div>
          <button style={{...bs.btnGold, opacity: waarom.trim()?1:0.4}}
            onClick={()=>{ if(waarom.trim()){ save('dyl_naam',naam||'Dylan'); save('dyl_waarom',waarom); onDone(); } }}>
            Dit is mijn anker 🌱
          </button>
          {!waarom.trim() && <p style={{textAlign:'center',fontSize:11,color:'var(--text-dim)',marginTop:12}}>Schrijf minstens iets neer, al is het één zin.</p>}
        </div>
      )
    }
  ];

  return (
    <div style={{minHeight:'100vh',minHeight:'100dvh',background:'var(--bg)',display:'flex',flexDirection:'column',alignItems:'center',justifyContent:'center',padding:'32px 24px'}}>
      <div style={{display:'flex',gap:6,marginBottom:40}}>
        {steps.map((_,i)=>(
          <div key={i} style={{width:i===step?20:6,height:6,borderRadius:3,background:i===step?'var(--gold)':i<step?'var(--text-dim)':'var(--bg3)',transition:'all 0.3s'}}/>
        ))}
      </div>
      <div style={{width:'100%',maxWidth:380}}>
        {steps[step].component}
      </div>
    </div>
  );
}

function App() {
  const [ready, setReady] = useState(()=>!!load('dyl_waarom',null));
  const [tab, setTab] = useState('ochtend');
  const [showLetter, setShowLetter] = useState(false);
  const [showWaarom, setShowWaarom] = useState(false);

  const naam = load('dyl_naam','Dylan');
  const waarom = load('dyl_waarom','');
  const dk = todayKey();

  const [morning, setMorning] = useState(()=>load(`dyl_m_${dk}`,{ energie:5, intentie:'', dankbaar:'' }));
  const [evening, setEvening] = useState(()=>load(`dyl_e_${dk}`,{ slaap:5, stress:5, trots:'', morgen:'', hoofd:'' }));

  useEffect(()=>{ save(`dyl_m_${dk}`, morning); }, [morning]);
  useEffect(()=>{ save(`dyl_e_${dk}`, evening); }, [evening]);

  const quote = getDayQuote();
  const hour = new Date().getHours();
  const greeting = hour < 12 ? 'Goedemorgen' : hour < 18 ? 'Goedemiddag' : 'Goedenavond';

  if (!ready) return <Onboarding onDone={()=>setReady(true)}/>;

  return (
    <div style={{minHeight:'100vh',minHeight:'100dvh',background:'var(--bg)',paddingBottom:60}}>

      <div style={{padding:'max(env(safe-area-inset-top,0px),20px) 20px 0',maxWidth:520,margin:'0 auto'}}>
        <div style={{display:'flex',alignItems:'flex-start',justifyContent:'space-between',marginBottom:20}}>
          <div>
            <div style={{fontSize:11,color:'var(--text-dim)',letterSpacing:2,textTransform:'uppercase',marginBottom:4}}>
              {new Date().toLocaleDateString('nl-BE',{weekday:'long',day:'numeric',month:'long'})}
            </div>
            <h1 style={{fontFamily:"'Cormorant Garamond',serif",fontSize:28,fontWeight:300,color:'#fff',lineHeight:1.1}}>
              {greeting},<br/><em style={{fontWeight:400}}>{naam}.</em>
            </h1>
          </div>
          <button onClick={()=>setShowLetter(true)} style={{background:'var(--gold-dim)',border:'1px solid rgba(201,169,110,0.3)',borderRadius:12,padding:'8px 12px',cursor:'pointer',fontSize:11,color:'var(--gold)',fontFamily:'DM Sans,sans-serif',fontWeight:500,letterSpacing:0.5,flexShrink:0,marginTop:4}}>
            💌 Brief
          </button>
        </div>

        <div style={{background:'var(--bg2)',borderRadius:18,padding:'18px 20px',marginBottom:6,border:'1px solid var(--border)',position:'relative',overflow:'hidden'}}>
          <div style={{position:'absolute',top:0,left:0,right:0,height:2,background:'linear-gradient(90deg,var(--gold),transparent)',opacity:0.6}}/>
          <div style={{fontSize:10,color:'var(--gold)',letterSpacing:2,textTransform:'uppercase',marginBottom:10,fontWeight:500}}>Quote van vandaag</div>
          <p style={{fontFamily:"'Cormorant Garamond',serif",fontSize:18,fontWeight:300,color:'var(--text)',lineHeight:1.6,fontStyle:'italic'}}>
            "{quote.text}"
          </p>
        </div>
      </div>

      <div style={{maxWidth:520,margin:'0 auto',padding:'8px 20px 4px'}}>
        <button onClick={()=>setShowWaarom(true)} style={{width:'100%',background:'transparent',border:'1px solid var(--border)',borderRadius:12,padding:'11px 16px',cursor:'pointer',display:'flex',alignItems:'center',gap:10,color:'var(--text-mid)',fontSize:12,fontFamily:'DM Sans,sans-serif',textAlign:'left'}}>
          <span style={{fontSize:16}}>🔥</span>
          <span>Mijn waarom teruglezen</span>
          <span style={{marginLeft:'auto',fontSize:14}}>›</span>
        </button>
      </div>

      <div style={{maxWidth:520,margin:'12px auto 0',padding:'0 20px'}}>
        <div style={{display:'flex',background:'var(--bg2)',borderRadius:14,padding:4,border:'1px solid var(--border)'}}>
          {[['ochtend','🌅 Ochtend'],['avond','🌙 Avond'],['week','📅 Week']].map(([t,l])=>(
            <button key={t} onClick={()=>setTab(t)} style={{
              flex:1,padding:'9px 6px',border:'none',borderRadius:10,
              background:tab===t?'var(--bg3)':'transparent',
              color:tab===t?'var(--text)':'var(--text-dim)',
              fontFamily:'DM Sans,sans-serif',fontSize:12,fontWeight:tab===t?500:400,
              cursor:'pointer',transition:'all 0.2s',
            }}>{l}</button>
          ))}
        </div>
      </div>

      <div style={{maxWidth:520,margin:'0 auto',padding:'20px 20px 0'}}>

        {tab === 'ochtend' && (
          <div style={{animation:'fadeUp 0.3s ease both'}}>
            <Section icon="⚡" title="Energie & motivatie vandaag">
              <SliderInput value={morning.energie} onChange={v=>setMorning(p=>({...p,energie:v}))} labels={['Leeg','Half','Vol']} color="var(--gold)"/>
            </Section>
            <Section icon="🎯" title="Mijn intentie voor vandaag">
              <TextArea placeholder="Vandaag wil ik me focussen op..." value={morning.intentie} onChange={v=>setMorning(p=>({...p,intentie:v}))} rows={3}/>
            </Section>
            <Section icon="🙏" title="Ik ben dankbaar voor...">
              <TextArea placeholder="Eén ding, groot of klein..." value={morning.dankbaar} onChange={v=>setMorning(p=>({...p,dankbaar:v}))} rows={2}/>
            </Section>
            <div style={{background:'var(--gold-dim)',border:'1px solid rgba(201,169,110,0.2)',borderRadius:14,padding:'14px 16px',marginTop:8}}>
              <p style={{fontFamily:"'Cormorant Garamond',serif",fontSize:15,fontStyle:'italic',color:'var(--gold-light)',lineHeight:1.7}}>
                "Schijn je licht, {naam}. Je hebt het zo hard in je zitten." 🤍
              </p>
            </div>
          </div>
        )}

        {tab === 'avond' && (
          <div style={{animation:'fadeUp 0.3s ease both'}}>
            <Section icon="😴" title="Slaapkwaliteit van vannacht">
              <SliderInput value={evening.slaap} onChange={v=>setEvening(p=>({...p,slaap:v}))} labels={['Slecht','Matig','Top']} color="#7ab8d4"/>
            </Section>
            <Section icon="🌊" title="Stress / hoofd vol vandaag?">
              <SliderInput value={evening.stress} onChange={v=>setEvening(p=>({...p,stress:v}))} labels={['Rustig','Middelmatig','Veel']} color="#d47a7a"/>
            </Section>
            <Section icon="🏆" title="Ik ben trots op mezelf omdat...">
              <TextArea placeholder="Al is het iets kleins — het telt." value={evening.trots} onChange={v=>setEvening(p=>({...p,trots:v}))} rows={2}/>
            </Section>
            <Section icon="💭" title="Wat zit er nog in mijn hoofd?">
              <TextArea placeholder="Laat het hier los. Schrijf het leeg." value={evening.hoofd} onChange={v=>setEvening(p=>({...p,hoofd:v}))} rows={3}/>
            </Section>
            <Section icon="🌱" title="Wat wil ik morgen anders of beter doen?">
              <TextArea placeholder="Eén kleine intentie voor morgen..." value={evening.morgen} onChange={v=>setEvening(p=>({...p,morgen:v}))} rows={2}/>
            </Section>
          </div>
        )}

        {tab === 'week' && (
          <div style={{animation:'fadeUp 0.3s ease both'}}>
            <WeekView naam={naam}/>
          </div>
        )}
      </div>

      {/* ── Brief modal ── */}
      {showLetter && (
        <Modal onClose={()=>setShowLetter(false)}>
          <div style={{fontSize:32,marginBottom:16,textAlign:'center'}}>💌</div>
          <h2 style={{fontFamily:"'Cormorant Garamond',serif",fontSize:22,fontWeight:400,color:'#fff',marginBottom:20,textAlign:'center'}}>Een brief van Wies</h2>
          <div style={{background:'var(--bg3)',borderRadius:14,padding:'22px 20px',border:'1px solid var(--border2)'}}>
            <p style={{fontFamily:"'Cormorant Garamond',serif",fontSize:17,fontWeight:300,color:'var(--text)',lineHeight:1.9,fontStyle:'italic'}}>
              Lieve Flup, bossbuddy, little bro,
            </p>
            <br/>
            <p style={{fontFamily:"'Cormorant Garamond',serif",fontSize:16,fontWeight:300,color:'var(--text)',lineHeight:1.9}}>
              Ik weet nog goed hoe het voelde in Thailand. Het moment dat we jou onderdompelden als bossbuddy. Niet zomaar een titel, maar een erkenning van wie je bent. Van wat je draagt. Van wat je geeft. Ik keek naar je op dat moment en dacht: deze mens weet nog niet half hoeveel hij waard is.
            </p>
            <br/>
            <p style={{fontFamily:"'Cormorant Garamond',serif",fontSize:16,fontWeight:300,color:'var(--text)',lineHeight:1.9}}>
              We hebben samen al best wat meegemaakt. Dingen die niet altijd makkelijk waren. Momenten waarop het leven zwaar aanvoelde, waarop de weg niet duidelijk was. En toch, telkens weer, stond jij daar. Soms wankelend, maar nooit gebroken. Dylan, dat is wie jij bent.
            </p>
            <br/>
            <p style={{fontFamily:"'Cormorant Garamond',serif",fontSize:16,fontWeight:300,color:'var(--text)',lineHeight:1.9}}>
              Jij bent een sterke beer. Dat ziet iedereen. Maar wat veel mensen niet zien, is dat kleine hartje daaronder. Het hart dat voelt en zorgt. Dat mensen wil optillen terwijl het zelf soms ook wel eens getild wil worden. Ik wil dat je weet dat het oké is om even moe te zijn. Dat je niet elke dag de sterkste hoeft te zijn. Dat je licht er altijd is, ook als jij het zelf even niet ziet.
            </p>
            <br/>
            <p style={{fontFamily:"'Cormorant Garamond',serif",fontSize:17,fontWeight:300,color:'var(--text)',lineHeight:1.9}}>
              Schijn je licht, kleine vriend. Want je hebt het zo hard in je zitten.
            </p>
            <br/>
            <p style={{fontFamily:"'Cormorant Garamond',serif",fontSize:18,fontWeight:400,color:'var(--gold)',lineHeight:1.9,fontStyle:'italic'}}>
              Wies is trots op je. Altijd. 🤍
            </p>
          </div>
        </Modal>
      )}

      {/* ── Waarom modal ── */}
      {showWaarom && (
        <Modal onClose={()=>setShowWaarom(false)}>
          <div style={{fontSize:32,marginBottom:16,textAlign:'center'}}>🔥</div>
          <h2 style={{fontFamily:"'Cormorant Garamond',serif",fontSize:22,fontWeight:400,color:'#fff',marginBottom:6,textAlign:'center'}}>Jouw waarom</h2>
          <p style={{fontSize:12,color:'var(--text-dim)',textAlign:'center',marginBottom:20}}>Dit schreef jij zelf. Lees het terug als je het nodig hebt.</p>
          <div style={{background:'var(--bg3)',borderRadius:14,padding:'20px 18px',border:'1px solid var(--border2)',marginBottom:16}}>
            <p style={{fontFamily:"'Cormorant Garamond',serif",fontSize:17,fontWeight:300,color:'var(--text)',lineHeight:1.9,whiteSpace:'pre-wrap'}}>
              {waarom}
            </p>
          </div>
          <button onClick={()=>{
            const nw = prompt('Wil je jouw waarom aanpassen?\n\nHuidige tekst:\n'+waarom+'\n\nNieuwe tekst:',waarom);
            if(nw&&nw.trim()){ save('dyl_waarom',nw.trim()); window.location.reload(); }
          }} style={{...bs.btnGhost,width:'100%'}}>✏️ Aanpassen</button>
        </Modal>
      )}
    </div>
  );
}

function WeekView({ naam }) {
  const days = [];
  for (let i=6; i>=0; i--) {
    const d = new Date(); d.setDate(d.getDate()-i);
    const k = d.toISOString().slice(0,10);
    const m = load(`dyl_m_${k}`,null);
    const e = load(`dyl_e_${k}`,null);
    days.push({ k, d, m, e });
  }

  return (
    <div>
      <h2 style={{fontFamily:"'Cormorant Garamond',serif",fontSize:22,fontWeight:300,color:'#fff',marginBottom:4}}>Jouw week</h2>
      <p style={{fontSize:12,color:'var(--text-dim)',marginBottom:20}}>Een terugblik op de afgelopen 7 dagen.</p>
      <div style={{background:'var(--bg2)',borderRadius:16,padding:'16px 18px',marginBottom:12,border:'1px solid var(--border)'}}>
        <div style={{fontSize:10,color:'var(--gold)',letterSpacing:2,textTransform:'uppercase',marginBottom:14,fontWeight:500}}>Energie deze week</div>
        <div style={{display:'flex',alignItems:'flex-end',gap:6,height:60}}>
          {days.map(({k,d,m})=>{
            const v = m?.energie||0;
            const h = v ? Math.max(8,(v/10)*52) : 4;
            const isToday = k===todayKey();
            return (
              <div key={k} style={{flex:1,display:'flex',flexDirection:'column',alignItems:'center',gap:4}}>
                <div style={{width:'100%',height:`${h}px`,borderRadius:4,background:v?(isToday?'var(--gold)':'rgba(201,169,110,0.4)'):'var(--bg3)',transition:'height 0.4s ease'}}/>
                <div style={{fontSize:8,color:isToday?'var(--gold)':'var(--text-dim)',fontWeight:isToday?600:400}}>
                  {d.toLocaleDateString('nl-BE',{weekday:'short'}).slice(0,2)}
                </div>
              </div>
            );
          })}
        </div>
      </div>
      {days.filter(({m,e})=>m||e).reverse().map(({k,d,m,e})=>(
        <div key={k} style={{background:'var(--bg2)',borderRadius:14,padding:'14px 16px',marginBottom:8,border:'1px solid var(--border)'}}>
          <div style={{fontSize:11,color:'var(--text-dim)',marginBottom:8,textTransform:'capitalize'}}>
            {d.toLocaleDateString('nl-BE',{weekday:'long',day:'numeric',month:'long'})}
          </div>
          {m?.intentie && <p style={{fontSize:13,color:'var(--text-mid)',marginBottom:4}}>🎯 <em style={{fontFamily:"'Cormorant Garamond',serif",fontSize:14}}>{m.intentie}</em></p>}
          {e?.trots && <p style={{fontSize:13,color:'var(--text-mid)',marginBottom:4}}>🏆 <em style={{fontFamily:"'Cormorant Garamond',serif",fontSize:14}}>{e.trots}</em></p>}
          {m?.dankbaar && <p style={{fontSize:13,color:'var(--text-mid)'}}>🙏 <em style={{fontFamily:"'Cormorant Garamond',serif",fontSize:14}}>{m.dankbaar}</em></p>}
        </div>
      ))}
      {days.filter(({m,e})=>m||e).length===0 && (
        <div style={{textAlign:'center',padding:'40px 0',color:'var(--text-dim)',fontSize:13}}>
          Nog niets ingevuld deze week.<br/>Begin vandaag. 🌱
        </div>
      )}
    </div>
  );
}

function Section({ icon, title, children }) {
  return (
    <div style={{background:'var(--bg2)',borderRadius:16,padding:'16px 18px',marginBottom:10,border:'1px solid var(--border)'}}>
      <div style={{display:'flex',alignItems:'center',gap:8,marginBottom:12}}>
        <span style={{fontSize:16}}>{icon}</span>
        <span style={{fontSize:12,fontWeight:500,color:'var(--text-mid)',letterSpacing:0.3}}>{title}</span>
      </div>
      {children}
    </div>
  );
}

function SliderInput({ value, onChange, labels, color }) {
  return (
    <div>
      <div style={{display:'flex',justifyContent:'space-between',marginBottom:10}}>
        {labels.map((l,i)=>(<span key={i} style={{fontSize:10,color:'var(--text-dim)'}}>{l}</span>))}
      </div>
      <input type="range" min={1} max={10} value={value} onChange={e=>onChange(parseInt(e.target.value))}/>
      <div style={{textAlign:'center',marginTop:8}}>
        <span style={{fontFamily:"'Cormorant Garamond',serif",fontSize:28,fontWeight:300,color}}>{value}</span>
        <span style={{fontSize:11,color:'var(--text-dim)',marginLeft:4}}>/10</span>
      </div>
    </div>
  );
}

function TextArea({ placeholder, value, onChange, rows=3 }) {
  return (
    <textarea rows={rows} placeholder={placeholder} value={value} onChange={e=>onChange(e.target.value)} style={{fontSize:14,lineHeight:1.7}}/>
  );
}

function Modal({ children, onClose }) {
  return (
    <div style={{position:'fixed',inset:0,background:'rgba(0,0,0,0.8)',zIndex:100,display:'flex',alignItems:'flex-end',animation:'fadeIn 0.2s ease'}} onClick={onClose}>
      <div style={{background:'var(--bg2)',borderRadius:'24px 24px 0 0',width:'100%',maxWidth:520,margin:'0 auto',padding:'24px 22px 48px',border:'1px solid var(--border2)',animation:'fadeUp 0.3s ease both',maxHeight:'88vh',overflowY:'auto'}} onClick={e=>e.stopPropagation()}>
        <div style={{width:36,height:4,background:'var(--bg3)',borderRadius:2,margin:'0 auto 24px'}}/>
        {children}
      </div>
    </div>
  );
}

const bs = {
  btnGold: {
    width:'100%',padding:'14px',borderRadius:14,border:'none',
    background:'linear-gradient(135deg,#c9a96e,#e8c97a)',
    color:'#1a1200',fontSize:14,fontWeight:600,cursor:'pointer',
    fontFamily:'DM Sans,sans-serif',letterSpacing:0.3,
    boxShadow:'0 4px 20px rgba(201,169,110,0.25)',
  },
  btnGhost: {
    padding:'11px',borderRadius:12,border:'1px solid var(--border2)',
    background:'transparent',color:'var(--text-mid)',fontSize:13,
    cursor:'pointer',fontFamily:'DM Sans,sans-serif',
  },
  input: {
    width:'100%',padding:'12px 14px',borderRadius:12,
    border:'1px solid rgba(255,255,255,0.1)',
    background:'var(--bg3)',color:'var(--text)',fontSize:15,
    fontFamily:'DM Sans,sans-serif',outline:'none',display:'block',
  },
};

ReactDOM.createRoot(document.getElementById('root')).render(<App/>);
</script>
</body>
</html>
