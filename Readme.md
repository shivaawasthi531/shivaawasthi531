<div align="center">

<!-- Inline 3D animated SVG header -->
<svg width="100%" viewBox="0 0 1000 300" xmlns="http://www.w3.org/2000/svg">
<defs>
  <linearGradient id="bg" x1="0" y1="0" x2="0" y2="1">
    <stop offset="0" stop-color="#05070a"/><stop offset="1" stop-color="#0d1117"/>
  </linearGradient>
  <radialGradient id="glow" cx="50%" cy="100%" r="60%">
    <stop offset="0" stop-color="#3ddc97" stop-opacity=".25"/><stop offset="1" stop-color="#3ddc97" stop-opacity="0"/>
  </radialGradient>
  <radialGradient id="glow2" cx="20%" cy="50%" r="50%">
    <stop offset="0" stop-color="#7c3aed" stop-opacity=".12"/><stop offset="1" stop-color="#7c3aed" stop-opacity="0"/>
  </radialGradient>
  <radialGradient id="glow3" cx="80%" cy="40%" r="45%">
    <stop offset="0" stop-color="#06b6d4" stop-opacity=".1"/><stop offset="1" stop-color="#06b6d4" stop-opacity="0"/>
  </radialGradient>
  <linearGradient id="tail" gradientUnits="userSpaceOnUse" x1="-140" y1="0" x2="0" y2="0">
    <stop offset="0" stop-color="#fff" stop-opacity="0"/><stop offset="1" stop-color="#fff" stop-opacity=".9"/>
  </linearGradient>
  <linearGradient id="nameGrad" x1="0" y1="0" x2="0" y2="1">
    <stop offset="0" stop-color="#ffffff"/>
    <stop offset="0.4" stop-color="#e0e7ff"/>
    <stop offset="0.7" stop-color="#a5b4fc"/>
    <stop offset="1" stop-color="#818cf8"/>
  </linearGradient>
  <filter id="nameShadow" x="-5%" y="-5%" width="110%" height="120%">
    <feDropShadow dx="0" dy="3" stdDeviation="4" flood-color="#7c3aed" flood-opacity=".4"/>
    <feDropShadow dx="0" dy="1" stdDeviation="1" flood-color="#3ddc97" flood-opacity=".2"/>
  </filter>
  <filter id="glowFilter" x="-50%" y="-50%" width="200%" height="200%">
    <feGaussianBlur stdDeviation="3" result="blur"/>
    <feMerge><feMergeNode in="blur"/><feMergeNode in="SourceGraphic"/></feMerge>
  </filter>
  <linearGradient id="lineGrad" x1="0" y1="0" x2="1" y2="0">
    <stop offset="0" stop-color="#3ddc97" stop-opacity="0"/>
    <stop offset=".2" stop-color="#3ddc97"/>
    <stop offset=".8" stop-color="#3ddc97"/>
    <stop offset="1" stop-color="#3ddc97" stop-opacity="0"/>
  </linearGradient>
  <linearGradient id="subGrad" x1="0" y1="0" x2="1" y2="0">
    <stop offset="0" stop-color="#8b949e"/>
    <stop offset=".5" stop-color="#c9d1d9"/>
    <stop offset="1" stop-color="#8b949e"/>
  </linearGradient>
</defs>
<style>
  .tw{animation:tw 4s ease-in-out infinite}
  @keyframes tw{0%,100%{opacity:.1}50%{opacity:.9}}
  .ss{opacity:0;animation:shoot 7s linear infinite}
  @keyframes shoot{
    0%{transform:rotate(28deg) translateX(0);opacity:0}
    3%{opacity:1}
    18%{transform:rotate(28deg) translateX(560px);opacity:0}
    100%{transform:rotate(28deg) translateX(560px);opacity:0}
  }
  .name{
    font:800 64px 'Segoe UI',Arial,sans-serif;
    letter-spacing:6px;
    animation:nameIn 1.2s cubic-bezier(.22,1,.36,1) forwards;
    opacity:0;
    transform-origin:center;
  }
  @keyframes nameIn{
    0%{opacity:0;transform:scale(.85) translateY(12px);filter:blur(6px)}
    60%{opacity:.8;filter:blur(0)}
    100%{opacity:1;transform:scale(1) translateY(0);filter:blur(0)}
  }
  .sub{
    font:500 18px 'Segoe UI',Arial,sans-serif;
    letter-spacing:6px;
    animation:subIn 1s 0.6s cubic-bezier(.22,1,.36,1) forwards;
    opacity:0;
  }
  @keyframes subIn{
    0%{opacity:0;transform:translateY(8px)}
    100%{opacity:1;transform:translateY(0)}
  }
  .line{
    animation:lineIn 0.8s 0.9s cubic-bezier(.22,1,.36,1) forwards;
    transform-origin:center;
  }
  @keyframes lineIn{
    0%{transform:scaleX(0);opacity:0}
    100%{transform:scaleX(1);opacity:1}
  }
  .orb{animation:orbFloat 6s ease-in-out infinite}
  @keyframes orbFloat{
    0%,100%{transform:translateY(0)}
    50%{transform:translateY(-12px)}
  }
  .ring{animation:pulse 3s ease-in-out infinite}
  @keyframes pulse{
    0%,100%{opacity:.15;transform:scale(1)}
    50%{opacity:.35;transform:scale(1.15)}
  }
</style>
<rect width="1000" height="300" fill="url(#bg)"/>
<rect width="1000" height="300" fill="url(#glow)"/>
<rect width="1000" height="300" fill="url(#glow2)"/>
<rect width="1000" height="300" fill="url(#glow3)"/>
<g class="orb" style="animation-delay:0s">
  <circle cx="120" cy="80" r="60" fill="#7c3aed" opacity=".04"/>
  <circle cx="120" cy="80" r="40" fill="#7c3aed" opacity=".06"/>
</g>
<g class="orb" style="animation-delay:2s">
  <circle cx="880" cy="220" r="70" fill="#06b6d4" opacity=".04"/>
  <circle cx="880" cy="220" r="45" fill="#06b6d4" opacity=".06"/>
</g>
<g class="orb" style="animation-delay:4s">
  <circle cx="500" cy="280" r="80" fill="#3ddc97" opacity=".03"/>
  <circle cx="500" cy="280" r="50" fill="#3ddc97" opacity=".05"/>
</g>
<circle class="ring" cx="500" cy="140" r="180" fill="none" stroke="#7c3aed" stroke-width=".5" opacity=".15"/>
<circle class="ring" cx="500" cy="140" r="140" fill="none" stroke="#3ddc97" stroke-width=".5" opacity=".12" style="animation-delay:1.5s"/>
<g fill="#fff">
  <circle class="tw" cx="60" cy="40" r="1.2" style="animation-delay:0s"/>
  <circle class="tw" cx="150" cy="90" r="1" style="animation-delay:.7s"/>
  <circle class="tw" cx="240" cy="30" r="1.5" style="animation-delay:1.4s"/>
  <circle class="tw" cx="330" cy="70" r="1" style="animation-delay:2.1s"/>
  <circle class="tw" cx="420" cy="35" r="1.2" style="animation-delay:2.8s"/>
  <circle class="tw" cx="520" cy="85" r="1" style="animation-delay:.4s"/>
  <circle class="tw" cx="610" cy="30" r="1.5" style="animation-delay:1.1s"/>
  <circle class="tw" cx="700" cy="75" r="1" style="animation-delay:1.8s"/>
  <circle class="tw" cx="790" cy="40" r="1.2" style="animation-delay:2.5s"/>
  <circle class="tw" cx="880" cy="95" r="1" style="animation-delay:3.2s"/>
  <circle class="tw" cx="950" cy="35" r="1.5" style="animation-delay:.9s"/>
  <circle class="tw" cx="90" cy="200" r="1" style="animation-delay:1.6s"/>
  <circle class="tw" cx="200" cy="260" r="1.2" style="animation-delay:2.3s"/>
  <circle class="tw" cx="310" cy="220" r="1" style="animation-delay:3s"/>
  <circle class="tw" cx="660" cy="250" r="1.2" style="animation-delay:.2s"/>
  <circle class="tw" cx="770" cy="215" r="1" style="animation-delay:1.3s"/>
  <circle class="tw" cx="870" cy="265" r="1.5" style="animation-delay:2.6s"/>
  <circle class="tw" cx="960" cy="210" r="1" style="animation-delay:3.4s"/>
</g>
<g transform="translate(100,0)"><g class="ss" style="animation-delay:0s"><line x1="-140" y1="0" x2="0" y2="0" stroke="url(#tail)" stroke-width="1.5" stroke-linecap="round"/><circle r="2" fill="#fff"/></g></g>
<g transform="translate(380,-10)"><g class="ss" style="animation-delay:2.3s"><line x1="-140" y1="0" x2="0" y2="0" stroke="url(#tail)" stroke-width="1.5" stroke-linecap="round"/><circle r="2" fill="#fff"/></g></g>
<g transform="translate(650,0)"><g class="ss" style="animation-delay:4.6s"><line x1="-140" y1="0" x2="0" y2="0" stroke="url(#tail)" stroke-width="1.5" stroke-linecap="round"/><circle r="2" fill="#fff"/></g></g>
<text x="500" y="150" text-anchor="middle" class="name" fill="url(#nameGrad)" filter="url(#nameShadow)">SHIVA AWASTHI</text>
<line class="line" x1="380" y1="172" x2="620" y2="172" stroke="url(#lineGrad)" stroke-width="2.5" stroke-linecap="round"/>
<circle cx="380" cy="172" r="2.5" fill="#3ddc97" opacity=".8"/>
<circle cx="620" cy="172" r="2.5" fill="#3ddc97" opacity=".8"/>
<text x="500" y="210" text-anchor="middle" class="sub" fill="url(#subGrad)">FULL-STACK · AI/ML · OPEN SOURCE</text>
<rect x="0" y="295" width="1000" height="5" fill="url(#lineGrad)" opacity=".3"/>
</svg>

<a href="https://github.com/shivaawasthi531">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=800&color=3DDC97&center=true&vCenter=true&width=700&lines=Building+AI-integrated+production+platforms;MERN+%7C+FastAPI+%7C+LLMs+%7C+NLP;Ex-Intern+%40+Enginow;GSSoC+'26+Contributor" alt="Typing SVG" />
</a>

<br/><br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-161b22?style=for-the-badge&logo=vercel&logoColor=white)](https://shiva-portfolio-chi-sage.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-161b22?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/shiva-awasthi-659681372)
[![GitHub](https://img.shields.io/badge/GitHub-161b22?style=for-the-badge&logo=github&logoColor=white)](https://github.com/shivaawasthi531)
[![Email](https://img.shields.io/badge/Email-161b22?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shivaawasthi531@gmail.com)

<img src="https://komarev.com/ghpvc/?username=shivaawasthi531&style=for-the-badge&color=3ddc97&labelColor=161b22&label=PROFILE+VIEWS" />

</div>

---

## 👨‍💻 About Me

I'm a **Full-Stack & AI Engineer** building production-ready, AI-integrated platforms at the intersection of **NLP, LLMs** and **modern web architectures**.

```yaml
name: Shiva Awasthi
role: Full-Stack & AI Engineer
education: B.Tech CSE @ K.R. Mangalam University
experience: Ex-Intern @ Enginow
open_source: GSSoC '26 Contributor
building: Verexa (98.83% accuracy fake-job detector)
focus: [MERN, FastAPI, LLMs, NLP, Android]
open_to: Internships, SWE roles, freelance projects
