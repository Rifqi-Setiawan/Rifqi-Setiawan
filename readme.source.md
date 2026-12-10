```aura width=900 height=280 link="https://portfolio.rifqisetiawan.my.id"
<div style={{ position: 'relative', display: 'flex', width: '100%', height: '100%', background: 'linear-gradient(135deg, #070b14 0%, #0b1424 55%, #0a1a2a 100%)', borderRadius: 18, overflow: 'hidden', fontFamily: 'Inter, sans-serif' }}>
  <style>{`
    @keyframes flow { from { stroke-dashoffset: 0; } to { stroke-dashoffset: -220; } }
    @keyframes pulse { 0%, 100% { opacity: 0.35; } 50% { opacity: 1; } }
    @keyframes blink { 0%, 49% { opacity: 1; } 50%, 100% { opacity: 0; } }
    #s1 { animation: flow 3.2s linear infinite; }
    #s2 { animation: flow 4.1s linear infinite 0.6s; }
    #s3 { animation: flow 3.6s linear infinite 1.3s; }
    #s4 { animation: flow 4.6s linear infinite 0.2s; }
    #s5 { animation: flow 3.9s linear infinite 2s; }
    #core { animation: pulse 2.8s ease-in-out infinite; }
    #n3 { animation: pulse 3.4s ease-in-out infinite 0.9s; }
    #n6 { animation: pulse 3.1s ease-in-out infinite 1.7s; }
    #cursor { animation: blink 1.1s steps(1) infinite; }
  `}</style>

  <svg width="900" height="280" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="glow" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(56,189,248,0.22)" />
        <stop offset="100%" stopColor="rgba(56,189,248,0)" />
      </radialGradient>
    </defs>
    <ellipse cx="690" cy="140" rx="230" ry="150" fill="url(#glow)" />

    <g stroke="rgba(148,163,184,0.22)" strokeWidth="1" fill="none">
      <line x1="690" y1="140" x2="560" y2="70" />
      <line x1="690" y1="140" x2="560" y2="210" />
      <line x1="690" y1="140" x2="800" y2="60" />
      <line x1="690" y1="140" x2="830" y2="160" />
      <line x1="690" y1="140" x2="760" y2="235" />
      <line x1="560" y1="70" x2="800" y2="60" />
      <line x1="560" y1="210" x2="760" y2="235" />
      <line x1="800" y1="60" x2="830" y2="160" />
      <line x1="830" y1="160" x2="760" y2="235" />
      <line x1="560" y1="70" x2="500" y2="140" />
      <line x1="560" y1="210" x2="500" y2="140" />
    </g>

    <g stroke="#38bdf8" strokeWidth="2" strokeLinecap="round" fill="none" strokeDasharray="10 210">
      <line id="s1" x1="560" y1="70" x2="690" y2="140" />
      <line id="s2" x1="690" y1="140" x2="830" y2="160" />
      <line id="s3" x1="560" y1="210" x2="690" y2="140" />
      <line id="s4" x1="690" y1="140" x2="800" y2="60" />
      <line id="s5" x1="500" y1="140" x2="560" y2="210" />
    </g>

    <circle id="core" cx="690" cy="140" r="13" fill="#0ea5e9" stroke="#7dd3fc" strokeWidth="2" />
    <circle cx="690" cy="140" r="24" fill="none" stroke="rgba(125,211,252,0.3)" strokeWidth="1" />
    <circle cx="560" cy="70" r="6" fill="#a78bfa" />
    <circle id="n3" cx="560" cy="210" r="6" fill="#34d399" />
    <circle cx="800" cy="60" r="6" fill="#f472b6" />
    <circle cx="830" cy="160" r="6" fill="#fbbf24" />
    <circle id="n6" cx="760" cy="235" r="6" fill="#38bdf8" />
    <circle cx="500" cy="140" r="5" fill="#94a3b8" />
  </svg>

  <div style={{ position: 'absolute', top: 0, left: 0, width: '100%', height: '100%', display: 'flex' }}>
    <span style={{ position: 'absolute', left: 595, top: 52, fontSize: 10, color: '#c4b5fd', letterSpacing: 1 }}>planner</span>
    <span style={{ position: 'absolute', left: 595, top: 214, fontSize: 10, color: '#6ee7b7', letterSpacing: 1 }}>reviewer</span>
    <span style={{ position: 'absolute', left: 812, top: 40, fontSize: 10, color: '#f9a8d4', letterSpacing: 1 }}>tools</span>
    <span style={{ position: 'absolute', left: 842, top: 170, fontSize: 10, color: '#fcd34d', letterSpacing: 1 }}>data</span>
    <span style={{ position: 'absolute', left: 772, top: 245, fontSize: 10, color: '#7dd3fc', letterSpacing: 1 }}>api</span>
    <span style={{ position: 'absolute', left: 466, top: 160, fontSize: 10, color: '#cbd5e1', letterSpacing: 1 }}>human</span>
  </div>

  <div style={{ position: 'relative', display: 'flex', flexDirection: 'column', justifyContent: 'center', paddingLeft: 48, width: 470, height: '100%' }}>
    <div style={{ display: 'flex', alignItems: 'center', fontSize: 13, color: '#38bdf8', letterSpacing: 1 }}>
      <span>~/rifqi $ whoami</span>
      <span id="cursor" style={{ marginLeft: 4, width: 8, height: 15, background: '#38bdf8' }} />
    </div>
    <span style={{ fontSize: 40, fontWeight: 700, color: '#f8fafc', letterSpacing: -1.5, lineHeight: 1.05, marginTop: 14 }}>Muhammad Rifqi</span>
    <span style={{ fontSize: 40, fontWeight: 700, color: '#f8fafc', letterSpacing: -1.5, lineHeight: 1.05 }}>Setiawan</span>
    <span style={{ fontSize: 14, color: '#94a3b8', marginTop: 14 }}>Agentic AI · Backend · Data Platforms</span>
    <div style={{ display: 'flex', marginTop: 18 }}>
      <span style={{ padding: '4px 12px', borderRadius: 100, fontSize: 11, color: '#7dd3fc', border: '1px solid rgba(56,189,248,0.35)', background: 'rgba(56,189,248,0.08)', marginRight: 8 }}>Telkom University</span>
      <span style={{ padding: '4px 12px', borderRadius: 100, fontSize: 11, color: '#cbd5e1', border: '1px solid rgba(148,163,184,0.3)', background: 'rgba(148,163,184,0.06)', marginRight: 8 }}>Bandung, ID</span>
      <span style={{ padding: '4px 12px', borderRadius: 100, fontSize: 11, color: '#6ee7b7', border: '1px solid rgba(52,211,153,0.35)', background: 'rgba(52,211,153,0.08)' }}>open to internships</span>
    </div>
  </div>
</div>
```

<p align="center">
  <a href="https://portfolio.rifqisetiawan.my.id">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=38BDF8&center=true&vCenter=true&width=640&lines=Building+agentic+AI+with+a+human+in+the+loop;Shipping+backends+in+Go%2C+Python+and+TypeScript;Designing+data+platforms+from+ingest+to+dashboard;Every+project+comes+with+a+live+demo" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://portfolio.rifqisetiawan.my.id"><img src="https://img.shields.io/badge/Portfolio-rifqisetiawan.my.id-0ea5e9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.instagram.com/rifqi.setiawann/"><img src="https://img.shields.io/badge/Instagram-@rifqi.setiawann-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./dark_mode.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./light_mode.svg" />
    <img src="./dark_mode.svg" alt="Neofetch-style card: Rifqi-Setiawan's ASCII portrait and GitHub info" width="100%" />
  </picture>
</p>

## 🛠️ Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,ts,go,dart,js,postgres&perline=8" alt="Languages" /><br/>
  <img src="https://skillicons.dev/icons?i=fastapi,nextjs,react,vite,tailwind,flutter,nodejs,docker&perline=8" alt="Frameworks and tools" /><br/>
  <img src="https://skillicons.dev/icons?i=git,github,githubactions,postman,vercel,linux&perline=8" alt="Workflow" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white" alt="PySpark" />
  <img src="https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white" alt="dbt" />
  <img src="https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white" alt="Snowflake" />
  <img src="https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black" alt="DuckDB" />
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rifqi-Setiawan/Rifqi-Setiawan/output/github-snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/Rifqi-Setiawan/Rifqi-Setiawan/output/github-snake.svg" alt="Snake eating my contribution graph" />
  </picture>
</p>

<p align="center">
  <img src="./output/bonsai.gif" width="300" alt="My git-bonsai, grown from my GitHub history" /><br/>
  <sub>🌳 A bonsai grown from my commit history with <a href="https://github.com/egorthinks/git-bonsai">git-bonsai</a></sub>
</p>
