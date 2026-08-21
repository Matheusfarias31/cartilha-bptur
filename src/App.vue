<template>

  <div>
    <div class="a11y-bar">
      <div class="container">
        <span style="margin-right:auto;font-family:var(--mono);letter-spacing:.05em;">PMPE · Governo de
          Pernambuco</span>
        <button :aria-pressed="contraste" @click="toggleContraste">◐ {{ t.a11yContrast }}</button>
      </div>
    </div>

    <header class="site">
      <div class="header-row">
        <a href="#home" class="brand">
          <span class="brasao" style="width:120px;height:140px;">
            <img src="/imagens/icone_bptur.png" alt="Brasão" style="width:100%;height:100%;object-fit:contain;">
          </span>
          <span class="brand-text">
            <strong>BPTur Pernambuco</strong>
            <span>Polícia Militar de PE</span>
          </span>
        </a>
        <nav class="main" :class="{ open: navOpen }" aria-label="Navegação principal">
          <a href="#home" @click="navOpen = false">{{ t.navHome }}</a>
          <a href="#explorar" @click="navOpen = false">{{ t.navExplore }}</a>
          <a href="#historia" @click="navOpen = false">{{ t.navHistory }}</a>
          <a href="#seguranca" @click="navOpen = false">{{ t.navSafety }}</a>
          <a href="#emergencia" @click="navOpen = false">{{ t.navEmergency }}</a>
          <a href="#bptur" @click="navOpen = false">{{ t.navBptur }}</a>
          <a href="#como-chegar" @click="navOpen = false">{{ t.navGetting }}</a>
          <a href="#guia" @click="navOpen = false">{{ t.navGuide }}</a>
        </nav>
        <div class="header-actions">
          <div class="lang-select">
            <button class="lang-btn" @click.stop="langMenuOpen = !langMenuOpen" :aria-expanded="langMenuOpen"
              aria-haspopup="true">
              🌐 {{ t.nome }} ⌄
            </button>
            <div class="lang-menu" v-if="langMenuOpen" role="menu">
              <button role="menuitem" v-for="(v, k) in langs" :key="k" @click="setLang(k)" :aria-current="lang === k">
                <span v-if="k === 'pt'">🇧🇷</span><span v-else-if="k === 'en'">🇺🇸</span><span
                  v-else-if="k === 'es'">🇪🇸</span><span v-else-if="k === 'fr'">🇫🇷</span>
                {{ v.nome }}
              </button>
            </div>
          </div>
          <a class="btn-emergencia" href="#emergencia">🚨 {{ t.emergencyBtn }}</a>
          <button class="burger" @click="navOpen = !navOpen" :aria-expanded="navOpen" aria-label="Abrir menu">☰</button>
        </div>
      </div>
    </header>

    <main id="conteudo">
      <!-- HERO -->
      <section id="home" class="hero" :style="{ '--rays-svg': raysBg }">
        <div class="container">
          <div class="hero-grid">
            <div>
              <div class="hero-eyebrow">🛡️ {{ t.heroEyebrow }}</div>
              <h1>{{ t.heroTitle }} <em>{{ t.heroTitleAccent }}</em></h1>
              <p class="lead">{{ t.heroLead }}</p>
              <div class="hero-ctas">
                <a href="#explorar" class="btn btn-gold">🗺️ {{ t.heroCta1 }}</a>
                <button class="btn btn-outline-light" @click="openHelp">🚨 {{ t.heroCta2 }}</button>
              </div>
            </div>
            <div class="hero-brasao-wrap">
              <div class="hero-brasao-card">
                <span class="brasao" style="width:120px;height:140px;">
                  <img src="/imagens/icone_bptur.png" alt="Brasão" style="width:100%;height:100%;object-fit:contain;">
                </span>
                <small>{{ t.brasaoNote }}</small>
              </div>
            </div>
          </div>

          <div class="quick-access">
            <div class="quick-grid">
              <a href="#explorar" class="qa-card"><span class="ic">🗺️</span><b>{{ t.qaMap }}</b></a>
              <a href="#emergencia" class="qa-card"><span class="ic">🚨</span><b>{{ t.qaEmergency }}</b></a>
              <a href="#seguranca" class="qa-card"><span class="ic">🛡️</span><b>{{ t.qaSafety }}</b></a>
              <a href="#historia" class="qa-card"><span class="ic">🏛️</span><b>{{ t.qaHistory }}</b></a>
              <a href="#como-chegar" class="qa-card"><span class="ic">🚌</span><b>{{ t.qaGetting }}</b></a>
              <a href="#" class="qa-card" @click.prevent="langMenuOpen = true"><span class="ic">🌎</span><b>{{ t.qaLang
                  }}</b></a>
              <a href="#explorar" class="qa-card"><span class="ic">📍</span><b>{{ t.qaSpots }}</b></a>
              <a href="#guia" class="qa-card"><span class="ic">ℹ️</span><b>{{ t.qaInfo }}</b></a>
            </div>
          </div>
        </div>
      </section>

      <!-- SEARCH -->
      <section class="search-wrap" style="padding:44px 0;position:relative;">
        <div class="container">
          <div class="search-title">🔎 {{ t.searchTitle }}</div>
          <div class="search-box">
            <label class="sr-only" for="global-search">{{ t.searchTitle }}</label>
            <input id="global-search" type="text" v-model="globalSearch" @input="doGlobalSearch"
              :placeholder="t.searchPlaceholder">
            <button @click="doGlobalSearch">{{ t.searchBtn }}</button>
          </div>
          <div class="search-results" v-if="globalSearchOpen && globalResults.length">
            <a href="#" v-for="p in globalResults" :key="p.id" @click.prevent="goToPoi(p)">
              <span>{{ p.ic }} {{ p.nome }}</span><span>→</span>
            </a>
          </div>
        </div>
      </section>

      <!-- WANNA GO -->
      <section class="wanna-go">
        <div class="container">
          <div class="section-head center">
            <div class="eyebrow">{{ t.wannaEyebrow }}</div>
            <h2>{{ t.wannaTitle }}</h2>
          </div>
          <div class="wanna-grid">
            <button class="wanna-btn" :class="{ ativo: wannaSel === 'history' }" @click="selectWanna('history')"><span
                class="ic">🏛️</span>{{ t.wannaHistory }}</button>
            <button class="wanna-btn" :class="{ ativo: wannaSel === 'beach' }" @click="selectWanna('beach')"><span
                class="ic">🏖️</span>{{ t.wannaBeach }}</button>
            <button class="wanna-btn" :class="{ ativo: wannaSel === 'culture' }" @click="selectWanna('culture')"><span
                class="ic">🎭</span>{{ t.wannaCulture }}</button>
            <button class="wanna-btn" :class="{ ativo: wannaSel === 'food' }" @click="selectWanna('food')"><span
                class="ic">🍽️</span>{{ t.wannaFood }}</button>
            <button class="wanna-btn" :class="{ ativo: wannaSel === 'photo' }" @click="selectWanna('photo')"><span
                class="ic">📸</span>{{ t.wannaPhoto }}</button>
            <button class="wanna-btn" :class="{ ativo: wannaSel === 'shop' }" @click="selectWanna('shop')"><span
                class="ic">🛍️</span>{{ t.wannaShop }}</button>
            <button class="wanna-btn" :class="{ ativo: wannaSel === 'safety' }" @click="selectWanna('safety')"><span
                class="ic">🛡️</span>{{ t.wannaSafety }}</button>
          </div>
          <div id="wanna-result" class="wanna-result" v-if="wannaSel">
            <template v-if="wannaSel !== 'safety'">
              <h4>{{ wannaMap()[wannaSel].label }}</h4>
              <ul>
                <li v-for="item in wannaItems()" :key="item">{{ item }}</li>
              </ul>
              <p class="legend-note"><a href="#explorar" @click="focusExplore">→ {{ t.exploreTitle }}</a></p>
            </template>
            <template v-else>
              <h4>{{ t.wannaSafety }}</h4>
              <p class="legend-note" style="margin:0;"><a href="#seguranca">→ {{ t.safetyTitle }}</a> · <a
                  href="#emergencia">→ {{ t.emgTitle }}</a></p>
            </template>
          </div>
        </div>
      </section>

      <!-- EXPLORE / MAP -->
      <section id="explorar">
        <div class="container">
          <div class="section-head">
            <div class="eyebrow">{{ t.exploreEyebrow }}</div>
            <h2>{{ t.exploreTitle }}</h2>
            <p>{{ t.exploreLead }}</p>
          </div>
          <div class="explore-layout">
            <div class="poi-list" role="list" aria-label="Lista de pontos turísticos">
              <div class="poi-filter">
                <input type="text" v-model="poiQuery" :placeholder="t.poiSearchPh"
                  aria-label="Pesquisar ponto turístico">
              </div>
              <button class="poi-item" v-for="p in filteredPois" :key="p.id"
                :class="{ ativo: selectedPoi && selectedPoi.id === p.id }" @click="selectPoi(p)">
                <span class="dot"></span>
                <span>
                  <b>{{ p.ic }} {{ p.nome }}</b>
                  <small>{{ p.endereco }}</small>
                </span>
              </button>
            </div>
            <div>
              <div id="map" role="application" aria-label="Mapa interativo de Recife"></div>
              <div id="poi-detail-panel" class="poi-card-detail card" v-if="selectedPoi">
                <span class="tag">{{ selectedPoi.cat }}</span>
                <div class="poi-photo">{{ selectedPoi.ic }}</div>
                <h3>{{ selectedPoi.nome }}</h3>
                <p>{{ selectedPoi.desc }}</p>
                <p><strong>{{ t.historyEyebrow }}:</strong> {{ selectedPoi.hist }}</p>
                <div class="poi-meta">
                  <div><span class="k">{{ t.hours }}</span><span>{{ selectedPoi.horario }}</span></div>
                  <div><span class="k">{{ t.address }}</span><span>{{ selectedPoi.endereco }}</span></div>
                </div>
                <div class="poi-actions">
                  <a class="btn-sm btn-navy" :href="directionsUrl(selectedPoi)" target="_blank" rel="noopener">🧭 {{
                    t.howToGet }}</a>
                  <a class="btn-sm btn-ghost" :href="mapUrl(selectedPoi)" target="_blank" rel="noopener">🗺️ {{
                    t.seeOnMap
                    }}</a>
                </div>
              </div>
              <div class="card" v-else style="margin-top:16px;text-align:center;color:var(--cinza-medio);">
                {{ t.selectAPlace }}
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HISTORY -->
      <section id="historia" style="background:#fff;">
        <div class="container">
          <div class="section-head">
            <div class="eyebrow">{{ t.historyEyebrow }}</div>
            <h2>{{ t.historyTitle }}</h2>
            <p>{{ t.historyLead }}</p>
          </div>
          <div class="timeline">
            <div class="tl-item" v-for="(h, i) in historia" :key="i" :class="{ aberto: tlOpenIndex === i }">
              <button class="tl-head" @click="toggleTl(i)" :aria-expanded="tlOpenIndex === i">
                <div class="tl-year">{{ h.ano }}</div>
                <h3>{{ h.titulo }}</h3>
              </button>
              <div class="tl-body">
                <p>{{ h.texto }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SAFETY -->
      <section id="seguranca">
        <div class="container">
          <div class="section-head">
            <div class="eyebrow">🛡️ {{ t.safetyEyebrow }}</div>
            <h2>{{ t.safetyTitle }}</h2>
            <p>{{ t.safetyLead }}</p>
          </div>
          <div class="safety-grid">
            <div class="safety-card" v-for="(s, i) in safetyTips" :key="i">
              <span class="ic">{{ s.ic }}</span>
              <p>{{ s.pt }}</p>
            </div>
          </div>

          <div style="margin-top:56px;">
            <h3 style="margin-bottom:18px;">🚨 {{ t.emergencyStepsTitle }}</h3>
            <div class="accordion">
              <div class="acc-item" v-for="(e, i) in emergencyScenarios" :key="i"
                :class="{ aberto: accOpenIndex === i }">
                <button class="acc-head" @click="toggleAcc(i)" :aria-expanded="accOpenIndex === i">
                  <span>{{ e.ic }} {{ e.tit }}</span>
                  <span>{{ accOpenIndex === i ? '−' : '+' }}</span>
                </button>
                <div class="acc-body">
                  <p>{{ e.texto }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- EMERGENCY -->
      <section id="emergencia" class="emergencia-section">
        <div class="container">
          <div class="section-head">
            <div class="eyebrow">🚨 {{ t.emgEyebrow }}</div>
            <h2>{{ t.emgTitle }}</h2>
            <p>{{ t.emgLead }}</p>
          </div>
          <div class="emg-grid">
            <a class="emg-card" href="tel:190"><span class="ic">🚔</span>
              <div class="num">190</div><b>Polícia Militar</b>
            </a>
            <a class="emg-card" href="tel:193"><span class="ic">🚒</span>
              <div class="num">193</div><b>Corpo de Bombeiros</b>
            </a>
            <a class="emg-card" href="tel:192"><span class="ic">🚑</span>
              <div class="num">192</div><b>SAMU</b>
            </a>
            <a class="emg-card" href="tel:+558133224867"><span class="ic">📞</span>
              <div class="num" style="font-size:1.05rem;">(81) 3322-4867</div><b>DPTUR — Delegacia de Proteção ao
                Turista</b>
            </a>
          </div>
          <div class="emg-note">⚠️ <span>{{ t.emgNote }}</span></div>

          <div class="bptur-contact">
            <div class="eyebrow">🛡️ BPTur</div>
            <h3>{{ t.bpturContactTitle }}</h3>
            <p style="max-width:640px;">A unidade responsável pela segurança turística em Pernambuco opera atualmente
              como
              Companhia Independente de Apoio ao Turista (CIATur/PMPE), em processo de ampliação para Batalhão (BPTur),
              com
              nova sede prevista no Recife Antigo.</p>
            <div class="bptur-contact-grid">
              <div>
                <div class="info-row"><span class="k">📞 Telefone</span><span class="v">(81) 3181-1700 / (81)
                    3181-3703</span>
                </div>
                <div class="info-row"><span class="k">✉️ E-mail</span><span class="v">ciatur@pm.pe.gov.br</span></div>
                <div class="info-row"><span class="k">📍 Endereço</span><span class="v">Praça do Carmo, nº 85 — Carmo,
                    Olinda
                    - PE</span></div>
              </div>
              <div>
                <div class="info-row"><span class="k">💬 WhatsApp</span><span class="v indisponivel">{{
                  t.infoUnavailable
                    }}</span></div>
                <div class="info-row"><span class="k">📱 Redes sociais</span><span class="v indisponivel">{{
                  t.infoUnavailable
                    }}</span></div>
                <div class="info-row"><span class="k">🌐 {{ t.officialSite }}</span><span class="v"><a
                      href="https://www.pm.pe.gov.br" target="_blank" rel="noopener">pm.pe.gov.br</a></span></div>
              </div>
            </div>
            <p class="legend-note">Dados de contato baseados em fontes oficiais da PMPE disponíveis publicamente. Como o
              BPTur
              está em fase de estruturação, confirme sempre as informações no canal oficial antes de qualquer
              atendimento
              presencial.</p>
          </div>
        </div>
      </section>

      <!-- INSTITUCIONAL -->
      <section id="bptur" style="background:#fff;">
        <div class="container">
          <div class="inst-layout">
            <div>
              <div class="eyebrow">{{ t.instEyebrow }}</div>
              <h2>{{ t.instTitle }}</h2>
              <p>O Batalhão de Polícia de Turismo (BPTur) é a unidade da Polícia Militar de Pernambuco dedicada à
                segurança e
                à orientação de turistas e visitantes. Sua origem está na Companhia Independente de Apoio ao Turista
                (CIATur),
                atualmente em processo de ampliação para status de Batalhão, com nova sede sendo instalada no Recife
                Antigo,
                próxima ao terminal de cruzeiros.</p>
              <p>A atuação da unidade combina policiamento ostensivo a pé e motorizado, apoio direto ao visitante,
                orientação
                sobre pontos turísticos e encaminhamento de ocorrências envolvendo turistas às delegacias
                especializadas, como
                a DPTUR. A unidade também reforça a segurança em sítios históricos, como o Centro Histórico de Olinda, e
                em
                grandes eventos turísticos do Estado.</p>
              <div class="inst-stats">
                <div class="inst-stat"><b>24h</b><span>Atuação contínua</span></div>
                <div class="inst-stat"><b>PMPE</b><span>Polícia Militar de PE</span></div>
                <div class="inst-stat"><b>SDS</b><span>Secretaria de Defesa Social</span></div>
              </div>
            </div>
            <div>
              <div class="card" style="background:var(--off-white);border:none;">
                <h4>🎯 Finalidade</h4>
                <p>Orientar, proteger e apoiar turistas nacionais e estrangeiros que visitam Pernambuco.</p>
                <h4>🚶 Atuação</h4>
                <p>Policiamento em pontos turísticos, centros históricos, praias e eventos.</p>
                <h4>🗣️ Atendimento</h4>
                <p>Suporte a ocorrências envolvendo turistas, em articulação com a Polícia Civil (DPTUR).</p>
              </div>
            </div>
          </div>

          <div style="margin-top:56px;">
            <h3>{{ t.galleryTitle }}</h3>
            <div class="gallery">
              <div class="gallery-item">🚓<span>Viatura em patrulhamento</span></div>
              <div class="gallery-item">🚶‍♂️<span>Orientação ao turista</span></div>
              <div class="gallery-item">🏖️<span>Policiamento na orla</span></div>
              <div class="gallery-item">🏛️<span>Centro histórico</span></div>
              <div class="gallery-item">🎪<span>Eventos turísticos</span></div>
              <div class="gallery-item">👮<span>Policiais em serviço</span></div>
            </div>
            <p class="legend-note">{{ t.galleryNote }}</p>
          </div>
        </div>
      </section>

      <!-- GETTING THERE -->
      <section id="como-chegar">
        <div class="container">
          <div class="section-head">
            <div class="eyebrow">{{ t.gettingEyebrow }}</div>
            <h2>{{ t.gettingTitle }}</h2>
          </div>
          <div class="route-form">
            <div>
              <label for="rf">{{ t.fromLabel }}</label>
              <input id="rf" type="text" v-model="routeFrom" placeholder="Seu hotel, endereço ou 'minha localização'">
            </div>
            <div>
              <label for="rt">{{ t.toLabel }}</label>
              <input id="rt" type="text" v-model="routeTo" placeholder="Ex.: Marco Zero, Recife">
            </div>
            <div>
              <label>Modo de transporte</label>
              <div class="modo-row">
                <button class="modo-btn" :class="{ ativo: routeMode === 'driving' }" @click="routeMode = 'driving'">🚗
                  Carro</button>
                <button class="modo-btn" :class="{ ativo: routeMode === 'walking' }" @click="routeMode = 'walking'">🚶 A
                  pé</button>
                <button class="modo-btn" :class="{ ativo: routeMode === 'transit' }" @click="routeMode = 'transit'">🚌
                  Transporte
                  público</button>
                <button class="modo-btn" :class="{ ativo: routeMode === 'bicycling' }"
                  @click="routeMode = 'bicycling'">🚲
                  Bicicleta</button>
              </div>
            </div>
            <button class="btn btn-gold" style="justify-content:center;" @click="traceRoute" :disabled="!routeTo">🧭 {{
              t.traceRoute }}</button>
            <p class="legend-note">A rota será aberta em um serviço de mapas externo, em nova aba.</p>
          </div>
        </div>
      </section>

      <!-- TRANSPORT -->
      <section style="background:#fff;">
        <div class="container">
          <div class="section-head">
            <div class="eyebrow">{{ t.transportEyebrow }}</div>
            <h2>{{ t.transportTitle }}</h2>
            <p>{{ t.transportNote }} <a href="https://www.granderecife.pe.gov.br" target="_blank"
                rel="noopener">granderecife.pe.gov.br</a></p>
          </div>
          <div class="transport-grid">
            <div class="transport-card" v-for="(tr, i) in transportInfo" :key="i">
              <div class="ic">{{ tr.ic }}</div>
              <h4>{{ tr.tit }}</h4>
              <p>{{ tr.texto }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- GUIDE -->
      <section id="guia">
        <div class="container">
          <div class="section-head">
            <div class="eyebrow">{{ t.guideEyebrow }}</div>
            <h2>{{ t.guideTitle }}</h2>
          </div>
          <div class="guide-tabs">
            <button class="guide-tab" :class="{ ativo: guideFilter === 'todos' }"
              @click="guideFilter = 'todos'">Todos</button>
            <button class="guide-tab" :class="{ ativo: guideFilter === 'historia' }"
              @click="guideFilter = 'historia'">🏛️
              História</button>
            <button class="guide-tab" :class="{ ativo: guideFilter === 'praia' }" @click="guideFilter = 'praia'">🏖️
              Praias</button>
            <button class="guide-tab" :class="{ ativo: guideFilter === 'cultura' }" @click="guideFilter = 'cultura'">🎭
              Cultura</button>
            <button class="guide-tab" :class="{ ativo: guideFilter === 'gastronomia' }"
              @click="guideFilter = 'gastronomia'">🍽️
              Gastronomia</button>
            <button class="guide-tab" :class="{ ativo: guideFilter === 'compras' }" @click="guideFilter = 'compras'">🛍️
              Compras</button>
            <button class="guide-tab" :class="{ ativo: guideFilter === 'fotos' }" @click="guideFilter = 'fotos'">📸
              Fotos</button>
            <button class="guide-tab" :class="{ ativo: guideFilter === 'familia' }"
              @click="guideFilter = 'familia'">👨‍👩‍👧‍👦
              Família</button>
          </div>
          <div class="guide-grid">
            <div class="guide-card" v-for="(g, i) in guiaFiltrado" :key="i">
              <div class="ph">{{ g.ic }}</div>
              <div class="bd">
                <h4>{{ g.tit }}</h4>
                <p>{{ g.desc }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CHECKLIST -->
      <section style="background:#fff;">
        <div class="container">
          <div class="section-head">
            <div class="eyebrow">✅ {{ t.checklistEyebrow }}</div>
            <h2>{{ t.checklistTitle }}</h2>
          </div>
          <div class="checklist">
            <label class="check-item" v-for="(c, i) in checklist" :key="i" :class="{ marcado: c.feito }">
              <input type="checkbox" v-model="c.feito">
              <span>{{ c.texto }}</span>
            </label>
            <div class="check-progress">
              <div class="check-progress-bar" :style="{ width: checklistPct + '%' }"></div>
            </div>
            <div class="check-progress-label">{{ checklistDone }}/{{ checklist.length }} {{ t.checklistProgress }}</div>
          </div>
        </div>
      </section>
    </main>

    <!-- FAB -->
    <button class="fab-ajuda" @click="openHelp">🚨 <span class="txt">{{ t.helpFabLabel }}</span></button>

    <!-- HELP MODAL -->
    <div class="modal-overlay" v-if="helpOpen" @click.self="closeHelp" role="dialog" aria-modal="true"
      :aria-label="t.helpModalTitle">
      <div class="modal-box">
        <button class="modal-close" @click="closeHelp" aria-label="Fechar">✕</button>
        <template v-if="helpScreen === 'menu'">
          <h3>🚨 {{ t.helpModalTitle }}</h3>
          <div class="help-options">
            <button class="help-opt" @click="goHelp('danger')"><span class="ic">🆘</span>{{ t.helpOpt1 }}</button>
            <button class="help-opt" @click="goHelp('theft')"><span class="ic">🎒</span>{{ t.helpOpt2 }}</button>
            <button class="help-opt" @click="goHelp('docs')"><span class="ic">📄</span>{{ t.helpOpt3 }}</button>
            <button class="help-opt" @click="goHelp('medical')"><span class="ic">🏥</span>{{ t.helpOpt4 }}</button>
            <button class="help-opt" @click="goHelp('lost')"><span class="ic">🗺️</span>{{ t.helpOpt5 }}</button>
            <button class="help-opt" @click="goHelp('bptur')"><span class="ic">🛡️</span>{{ t.helpOpt6 }}</button>
          </div>
        </template>
        <template v-else-if="helpScreen === 'danger'">
          <h3>🆘 {{ t.helpOpt1 }}</h3>
          <div class="help-detail">
            <p>Procure imediatamente um local público e seguro (comércio, hotel, posto policial) e acione a Polícia
              Militar.</p>
            <a class="btn-sm btn-navy" href="tel:190">📞 Ligar 190 agora</a>
          </div>
        </template>
        <template v-else-if="helpScreen === 'theft'">
          <h3>🎒 {{ t.helpOpt2 }}</h3>
          <div class="help-detail">
            <p>Não reaja fisicamente. Assim que estiver seguro, acione a Polícia Militar e registre um Boletim de
              Ocorrência na delegacia mais próxima.</p>
            <a class="btn-sm btn-navy" href="tel:190">📞 Ligar 190</a>
          </div>
        </template>
        <template v-else-if="helpScreen === 'docs'">
          <h3>📄 {{ t.helpOpt3 }}</h3>
          <div class="help-detail">
            <p>Registre um Boletim de Ocorrência na Polícia Civil e, se for estrangeiro, contate o consulado do seu
              país.</p>
            <a class="btn-sm btn-navy" href="tel:+558133224867">📞 DPTUR (81) 3322-4867</a>
          </div>
        </template>
        <template v-else-if="helpScreen === 'medical'">
          <h3>🏥 {{ t.helpOpt4 }}</h3>
          <div class="help-detail">
            <p>Ligue imediatamente para o SAMU e mantenha a calma até a chegada do socorro.</p>
            <a class="btn-sm btn-navy" href="tel:192">📞 Ligar 192 (SAMU)</a>
          </div>
        </template>
        <template v-else-if="helpScreen === 'lost'">
          <h3>🗺️ {{ t.helpOpt5 }}</h3>
          <div class="help-detail">
            <p>Abra o mapa interativo para localizar pontos de referência próximos ou trace uma rota até um destino
              seguro.</p>
            <a class="btn-sm btn-navy" href="#explorar" @click="closeHelp">🗺️ Abrir mapa</a>
          </div>
        </template>
        <template v-else-if="helpScreen === 'bptur'">
          <h3>🛡️ {{ t.helpOpt6 }}</h3>
          <div class="help-detail">
            <p>Fale com a unidade responsável pelo apoio ao turista em Pernambuco (CIATur/BPTur).</p>
            <a class="btn-sm btn-navy" href="tel:+558131811700">📞 (81) 3181-1700</a>
            <a class="btn-sm btn-ghost" href="https://www.pm.pe.gov.br" target="_blank" rel="noopener">🌐 Site da
              PMPE</a>
          </div>
        </template>
        <button class="btn-sm btn-ghost" style="margin-top:18px;" @click="goHelp('menu')" v-if="helpScreen !== 'menu'">←
          Voltar</button>
      </div>
    </div>

    <footer class="site">
      <div class="container">
        <div class="footer-grid">
          <div>
            <div class="footer-brand">
              <span class="brasao" style="width:120px;height:140px;">
                <img src="/imagens/icone_bptur.png" alt="Brasão" style="width:100%;height:100%;object-fit:contain;">
              </span>
              <div>
                <strong>BPTur Pernambuco</strong>
                <p style="color:#93a5c0;font-size:.85rem;margin-top:6px;">Polícia Militar de Pernambuco — Secretaria de
                  Defesa Social (SDS/PE).</p>
              </div>
            </div>
            <div class="footer-disclaimer">{{ t.footerNote }}</div>
          </div>
          <div>
            <h5>{{ t.footerInst }}</h5>
            <ul>
              <li><a href="#bptur">{{ t.navBptur }}</a></li>
              <li><a href="https://www.pm.pe.gov.br" target="_blank" rel="noopener">PMPE</a></li>
              <li><a href="https://www.sds.pe.gov.br" target="_blank" rel="noopener">SDS Pernambuco</a></li>
            </ul>
          </div>
          <div>
            <h5>{{ t.footerQuick }}</h5>
            <ul>
              <li><a href="#emergencia">{{ t.navEmergency }}</a></li>
              <li><a href="#seguranca">{{ t.navSafety }}</a></li>
              <li><a href="#explorar">{{ t.navExplore }}</a></li>
            </ul>
          </div>
          <div>
            <h5>{{ t.footerLegal }}</h5>
            <ul>
              <li><a href="#">Política de privacidade</a></li>
              <li><a href="#">Acessibilidade</a></li>
            </ul>
          </div>
        </div>
        <div class="footer-bottom">
          <span>© 2026 BPTur / PMPE — Portal informativo e turístico, sem vínculo comercial.</span>
          <span>Fonte de dados: canais públicos da PMPE, SDS/PE e Governo de Pernambuco.</span>
        </div>
      </div>
    </footer>
  </div>

</template>

<script>
import L from 'leaflet';
import 'leaflet/dist/leaflet.css';


/* ---------------- DATA ---------------- */

const I18N = {
  pt: {
    flagLabel: "Português", nome: "Português",
    navHome: "Início", navExplore: "Explorar Recife", navHistory: "História", navSafety: "Segurança",
    navEmergency: "Emergência", navBptur: "BPTur", navGetting: "Como Chegar", navGuide: "Guia do Turista", navLang: "Idioma",
    emergencyBtn: "Emergência",
    heroEyebrow: "Batalhão de Polícia de Turismo · PMPE",
    heroTitle: "BPTur", heroTitleAccent: "Pernambuco",
    heroLead: "Segurança, orientação e proteção para quem visita Pernambuco.",
    heroCta1: "Explorar Recife", heroCta2: "Preciso de ajuda",
    brasaoNote: "PRA SERVIR E PROTEGER! BPTur!",
    qaMap: "Mapa turístico", qaEmergency: "Emergência", qaSafety: "Dicas de segurança", qaHistory: "História de Recife",
    qaGetting: "Como chegar", qaLang: "Idiomas", qaSpots: "Pontos turísticos", qaInfo: "Informações ao turista",
    wannaEyebrow: "Comece por aqui", wannaTitle: "Onde você quer ir em Recife?",
    wannaHistory: "Quero conhecer a história", wannaBeach: "Quero conhecer as praias", wannaCulture: "Quero conhecer a cultura",
    wannaFood: "Quero conhecer a gastronomia", wannaPhoto: "Quero tirar fotos", wannaShop: "Quero fazer compras",
    wannaSafety: "Quero informações de segurança",
    searchTitle: "O que você procura em Recife?", searchPlaceholder: "Pontos turísticos, museus, praias, delegacias...", searchBtn: "Buscar",
    exploreEyebrow: "Mapa interativo", exploreTitle: "Explore Recife",
    exploreLead: "Encontre os principais pontos turísticos e históricos de Recife. Toque em um marcador ou selecione um item da lista para ver detalhes.",
    poiSearchPh: "Pesquisar local...",
    howToGet: "Como chegar", seeOnMap: "Ver no mapa", close: "Fechar",
    hours: "Horário", address: "Endereço", selectAPlace: "Selecione um local na lista ou no mapa para ver os detalhes.",
    historyEyebrow: "Linha do tempo", historyTitle: "Recife: história e cultura",
    historyLead: "Da formação dos primeiros povoados ao centro cultural vibrante de hoje — conheça os momentos que moldaram Recife.",
    safetyEyebrow: "Turista Seguro", safetyTitle: "Orientações de segurança",
    safetyLead: "Recomendações práticas para tornar sua visita mais tranquila. Estas orientações são informativas e não substituem o atendimento das autoridades.",
    emergencyStepsTitle: "O que fazer em uma situação de emergência?",
    emgEyebrow: "Emergência", emgTitle: "Contatos de emergência",
    emgLead: "Em caso de emergência imediata, ligue para o número correspondente ao serviço.",
    emgCall: "Ligar agora",
    emgNote: "Em caso de emergência imediata, ligue para o número correspondente ao serviço de emergência.",
    bpturContactTitle: "BPTur / CIATur Pernambuco",
    infoUnavailable: "Informação não disponível — consulte o canal oficial",
    officialSite: "Site oficial da PMPE",
    instEyebrow: "Conheça", instTitle: "Conheça o BPTur",
    galleryTitle: "BPTur em ação",
    galleryNote: "Espaço reservado para imagens oficiais do BPTur/PMPE. Substitua pelos registros institucionais licenciados.",
    gettingEyebrow: "Ferramenta", gettingTitle: "Como chegar?",
    fromLabel: "De", toLabel: "Para", traceRoute: "Traçar rota",
    transportEyebrow: "Mobilidade", transportTitle: "Como se locomover em Recife",
    transportNote: "Horários, tarifas e itinerários podem mudar. Consulte sempre fontes oficiais para informações atualizadas.",
    guideEyebrow: "Guia do turista", guideTitle: "Recife para turistas",
    checklistEyebrow: "Antes de sair", checklistTitle: "Checklist do turista",
    checklistProgress: "itens concluídos",
    helpFabLabel: "Preciso de ajuda",
    helpModalTitle: "Como podemos ajudar?",
    helpOpt1: "Estou em perigo", helpOpt2: "Fui vítima de roubo/furto", helpOpt3: "Perdi meus documentos",
    helpOpt4: "Preciso de atendimento médico", helpOpt5: "Estou perdido", helpOpt6: "Preciso falar com o BPTur",
    footerNote: "Este site tem finalidade informativa e turística. Para emergências, utilize os canais oficiais de atendimento.",
    footerInst: "Institucional", footerQuick: "Acesso rápido", footerLegal: "Legal",
    a11yFont: "Fonte", a11yContrast: "Alto contraste",
  },
  en: {
    flagLabel: "English", nome: "English",
    navHome: "Home", navExplore: "Explore Recife", navHistory: "History", navSafety: "Safety",
    navEmergency: "Emergency", navBptur: "BPTur", navGetting: "Getting There", navGuide: "Tourist Guide", navLang: "Language",
    emergencyBtn: "Emergency",
    heroEyebrow: "Tourist Police Battalion · PMPE",
    heroTitle: "BPTur", heroTitleAccent: "Pernambuco",
    heroLead: "Safety, guidance and protection for visitors to Pernambuco.",
    heroCta1: "Explore Recife", heroCta2: "I need help",
    brasaoNote: "TO SERVE AND PROTECT! BPTur!",
    qaMap: "Tourist map", qaEmergency: "Emergency", qaSafety: "Safety tips", qaHistory: "History of Recife",
    qaGetting: "Getting there", qaLang: "Languages", qaSpots: "Landmarks", qaInfo: "Tourist information",
    wannaEyebrow: "Start here", wannaTitle: "Where do you want to go in Recife?",
    wannaHistory: "I want history", wannaBeach: "I want beaches", wannaCulture: "I want culture",
    wannaFood: "I want local food", wannaPhoto: "I want photo spots", wannaShop: "I want shopping",
    wannaSafety: "I want safety info",
    searchTitle: "What are you looking for in Recife?", searchPlaceholder: "Landmarks, museums, beaches, police stations...", searchBtn: "Search",
    exploreEyebrow: "Interactive map", exploreTitle: "Explore Recife",
    exploreLead: "Find the main tourist and historic landmarks in Recife. Tap a marker or a list item to see details.",
    poiSearchPh: "Search a place...",
    howToGet: "Directions", seeOnMap: "View on map", close: "Close",
    hours: "Hours", address: "Address", selectAPlace: "Select a place from the list or the map to see details.",
    historyEyebrow: "Timeline", historyTitle: "Recife: history and culture",
    historyLead: "From the first settlements to today's vibrant cultural hub — discover the moments that shaped Recife.",
    safetyEyebrow: "Safe Tourist", safetyTitle: "Safety guidance",
    safetyLead: "Practical recommendations to make your visit safer. This guidance is informational and does not replace assistance from the authorities.",
    emergencyStepsTitle: "What to do in an emergency?",
    emgEyebrow: "Emergency", emgTitle: "Emergency contacts",
    emgLead: "For an immediate emergency, call the number for the relevant service.",
    emgCall: "Call now",
    emgNote: "For an immediate emergency, call the number for the relevant emergency service.",
    bpturContactTitle: "BPTur / CIATur Pernambuco",
    infoUnavailable: "Information not available — please check the official channel",
    officialSite: "PMPE official website",
    instEyebrow: "About us", instTitle: "About BPTur",
    galleryTitle: "BPTur in action",
    galleryNote: "Space reserved for official BPTur/PMPE images. Replace with licensed institutional photos.",
    gettingEyebrow: "Tool", gettingTitle: "Getting there",
    fromLabel: "From", toLabel: "To", traceRoute: "Get directions",
    transportEyebrow: "Mobility", transportTitle: "Getting around Recife",
    transportNote: "Schedules, fares and routes may change. Always check official sources for up-to-date information.",
    guideEyebrow: "Tourist guide", guideTitle: "Recife for tourists",
    checklistEyebrow: "Before you go", checklistTitle: "Tourist checklist",
    checklistProgress: "items completed",
    helpFabLabel: "I need help",
    helpModalTitle: "How can we help?",
    helpOpt1: "I'm in danger", helpOpt2: "I was robbed", helpOpt3: "I lost my documents",
    helpOpt4: "I need medical help", helpOpt5: "I'm lost", helpOpt6: "I need to contact BPTur",
    footerNote: "This site is for informational and tourism purposes. For emergencies, use official service channels.",
    footerInst: "Institutional", footerQuick: "Quick access", footerLegal: "Legal",
    a11yFont: "Font", a11yContrast: "High contrast",
  },
  es: {
    flagLabel: "Español", nome: "Español",
    navHome: "Inicio", navExplore: "Explorar Recife", navHistory: "Historia", navSafety: "Seguridad",
    navEmergency: "Emergencia", navBptur: "BPTur", navGetting: "Cómo llegar", navGuide: "Guía turística", navLang: "Idioma",
    emergencyBtn: "Emergencia",
    heroEyebrow: "Batallón de Policía Turística · PMPE",
    heroTitle: "BPTur", heroTitleAccent: "Pernambuco",
    heroLead: "Seguridad, orientación y protección para quienes visitan Pernambuco.",
    heroCta1: "Explorar Recife", heroCta2: "Necesito ayuda",
    brasaoNote: "¡PARA SERVIR Y PROTEGER! BPTur!",
    qaMap: "Mapa turístico", qaEmergency: "Emergencia", qaSafety: "Consejos de seguridad", qaHistory: "Historia de Recife",
    qaGetting: "Cómo llegar", qaLang: "Idiomas", qaSpots: "Puntos turísticos", qaInfo: "Información turística",
    wannaEyebrow: "Empieza aquí", wannaTitle: "¿A dónde quieres ir en Recife?",
    wannaHistory: "Quiero conocer la historia", wannaBeach: "Quiero conocer las playas", wannaCulture: "Quiero conocer la cultura",
    wannaFood: "Quiero conocer la gastronomía", wannaPhoto: "Quiero tomar fotos", wannaShop: "Quiero ir de compras",
    wannaSafety: "Quiero información de seguridad",
    searchTitle: "¿Qué buscas en Recife?", searchPlaceholder: "Puntos turísticos, museos, playas, comisarías...", searchBtn: "Buscar",
    exploreEyebrow: "Mapa interactivo", exploreTitle: "Explora Recife",
    exploreLead: "Encuentra los principales puntos turísticos e históricos de Recife. Toca un marcador o un elemento de la lista para ver detalles.",
    poiSearchPh: "Buscar un lugar...",
    howToGet: "Cómo llegar", seeOnMap: "Ver en el mapa", close: "Cerrar",
    hours: "Horario", address: "Dirección", selectAPlace: "Selecciona un lugar en la lista o en el mapa para ver los detalles.",
    historyEyebrow: "Línea de tiempo", historyTitle: "Recife: historia y cultura",
    historyLead: "Desde los primeros asentamientos hasta el vibrante centro cultural actual — conoce los momentos que dieron forma a Recife.",
    safetyEyebrow: "Turista Seguro", safetyTitle: "Orientaciones de seguridad",
    safetyLead: "Recomendaciones prácticas para que tu visita sea más tranquila. Esta información es orientativa y no sustituye la atención de las autoridades.",
    emergencyStepsTitle: "¿Qué hacer en una emergencia?",
    emgEyebrow: "Emergencia", emgTitle: "Contactos de emergencia",
    emgLead: "En caso de emergencia inmediata, llama al número correspondiente al servicio.",
    emgCall: "Llamar ahora",
    emgNote: "En caso de emergencia inmediata, llama al número correspondiente al servicio de emergencia.",
    bpturContactTitle: "BPTur / CIATur Pernambuco",
    infoUnavailable: "Información no disponible — consulta el canal oficial",
    officialSite: "Sitio oficial de la PMPE",
    instEyebrow: "Conócenos", instTitle: "Conoce al BPTur",
    galleryTitle: "BPTur en acción",
    galleryNote: "Espacio reservado para imágenes oficiales del BPTur/PMPE. Sustituir por registros institucionales con licencia.",
    gettingEyebrow: "Herramienta", gettingTitle: "¿Cómo llegar?",
    fromLabel: "Desde", toLabel: "Hasta", traceRoute: "Trazar ruta",
    transportEyebrow: "Movilidad", transportTitle: "Cómo moverse en Recife",
    transportNote: "Horarios, tarifas y rutas pueden cambiar. Consulta siempre fuentes oficiales para información actualizada.",
    guideEyebrow: "Guía turística", guideTitle: "Recife para turistas",
    checklistEyebrow: "Antes de salir", checklistTitle: "Checklist del turista",
    checklistProgress: "elementos completados",
    helpFabLabel: "Necesito ayuda",
    helpModalTitle: "¿Cómo podemos ayudar?",
    helpOpt1: "Estoy en peligro", helpOpt2: "Fui víctima de robo/hurto", helpOpt3: "Perdí mis documentos",
    helpOpt4: "Necesito atención médica", helpOpt5: "Estoy perdido", helpOpt6: "Necesito hablar con el BPTur",
    footerNote: "Este sitio tiene fines informativos y turísticos. Para emergencias, utiliza los canales oficiales de atención.",
    footerInst: "Institucional", footerQuick: "Acceso rápido", footerLegal: "Legal",
    a11yFont: "Fuente", a11yContrast: "Alto contraste",
  },
  fr: {
    flagLabel: "Français", nome: "Français",
    navHome: "Accueil", navExplore: "Explorer Recife", navHistory: "Histoire", navSafety: "Sécurité",
    navEmergency: "Urgence", navBptur: "BPTur", navGetting: "Itinéraire", navGuide: "Guide touristique", navLang: "Langue",
    emergencyBtn: "Urgence",
    heroEyebrow: "Bataillon de Police Touristique · PMPE",
    heroTitle: "BPTur", heroTitleAccent: "Pernambuco",
    heroLead: "Sécurité, orientation et protection pour les visiteurs du Pernambouc.",
    heroCta1: "Explorer Recife", heroCta2: "J'ai besoin d'aide",
    brasaoNote: "POUR SERVIR ET PROTÉGER! BPTur!",
    qaMap: "Carte touristique", qaEmergency: "Urgence", qaSafety: "Conseils de sécurité", qaHistory: "Histoire de Recife",
    qaGetting: "Itinéraire", qaLang: "Langues", qaSpots: "Sites touristiques", qaInfo: "Informations touristiques",
    wannaEyebrow: "Commencez ici", wannaTitle: "Où voulez-vous aller à Recife ?",
    wannaHistory: "Je veux découvrir l'histoire", wannaBeach: "Je veux découvrir les plages", wannaCulture: "Je veux découvrir la culture",
    wannaFood: "Je veux découvrir la gastronomie", wannaPhoto: "Je veux prendre des photos", wannaShop: "Je veux faire du shopping",
    wannaSafety: "Je veux des informations de sécurité",
    searchTitle: "Que recherchez-vous à Recife ?", searchPlaceholder: "Sites touristiques, musées, plages, commissariats...", searchBtn: "Rechercher",
    exploreEyebrow: "Carte interactive", exploreTitle: "Explorez Recife",
    exploreLead: "Découvrez les principaux sites touristiques et historiques de Recife. Touchez un marqueur ou un élément de la liste pour voir les détails.",
    poiSearchPh: "Rechercher un lieu...",
    howToGet: "Itinéraire", seeOnMap: "Voir sur la carte", close: "Fermer",
    hours: "Horaires", address: "Adresse", selectAPlace: "Sélectionnez un lieu dans la liste ou sur la carte pour voir les détails.",
    historyEyebrow: "Chronologie", historyTitle: "Recife : histoire et culture",
    historyLead: "De la formation des premiers villages au centre culturel vibrant d'aujourd'hui — découvrez les moments qui ont façonné Recife.",
    safetyEyebrow: "Touriste en sécurité", safetyTitle: "Conseils de sécurité",
    safetyLead: "Recommandations pratiques pour rendre votre visite plus sereine. Ces conseils sont informatifs et ne remplacent pas l'assistance des autorités.",
    emergencyStepsTitle: "Que faire en cas d'urgence ?",
    emgEyebrow: "Urgence", emgTitle: "Contacts d'urgence",
    emgLead: "En cas d'urgence immédiate, appelez le numéro correspondant au service.",
    emgCall: "Appeler maintenant",
    emgNote: "En cas d'urgence immédiate, appelez le numéro correspondant au service d'urgence.",
    bpturContactTitle: "BPTur / CIATur Pernambuco",
    infoUnavailable: "Information non disponible — consultez le canal officiel",
    officialSite: "Site officiel de la PMPE",
    instEyebrow: "À propos", instTitle: "Découvrez le BPTur",
    galleryTitle: "Le BPTur en action",
    galleryNote: "Espace réservé aux images officielles du BPTur/PMPE. À remplacer par des photos institutionnelles sous licence.",
    gettingEyebrow: "Outil", gettingTitle: "Comment y aller ?",
    fromLabel: "De", toLabel: "À", traceRoute: "Tracer l'itinéraire",
    transportEyebrow: "Mobilité", transportTitle: "Se déplacer à Recife",
    transportNote: "Les horaires, tarifs et itinéraires peuvent changer. Consultez toujours les sources officielles pour des informations à jour.",
    guideEyebrow: "Guide touristique", guideTitle: "Recife pour les touristes",
    checklistEyebrow: "Avant de partir", checklistTitle: "Checklist du touriste",
    checklistProgress: "éléments complétés",
    helpFabLabel: "J'ai besoin d'aide",
    helpModalTitle: "Comment pouvons-nous aider ?",
    helpOpt1: "Je suis en danger", helpOpt2: "J'ai été volé", helpOpt3: "J'ai perdu mes documents",
    helpOpt4: "J'ai besoin d'aide médicale", helpOpt5: "Je suis perdu", helpOpt6: "Je dois contacter le BPTur",
    footerNote: "Ce site a une finalité informative et touristique. Pour les urgences, utilisez les canaux officiels.",
    footerInst: "Institutionnel", footerQuick: "Accès rapide", footerLegal: "Légal",
    a11yFont: "Police", a11yContrast: "Contraste élevé",
  }
};

const POIS = [
  {
    id: 'marco-zero', nome: 'Marco Zero', cat: 'historia', lat: -8.0632, lng: -34.8711, ic: '📍',
    desc: 'Praça circular no coração do Recife Antigo, ponto de referência de onde se contam as distâncias da cidade.',
    hist: 'Reformulada diversas vezes ao longo do século XX, tornou-se palco de shows, festas populares e do Carnaval multidão do Recife.',
    horario: 'Aberto 24h (área pública)', endereco: 'Praça Rio Branco, Recife Antigo, Recife - PE'
  },
  {
    id: 'recife-antigo', nome: 'Recife Antigo', cat: 'historia', lat: -8.0620, lng: -34.8700, ic: '🏙️',
    desc: 'Bairro histórico com ruas coloniais, casarios coloridos, galerias de arte, bares e vida noturna.',
    hist: 'Núcleo original da cidade, formado a partir do povoado portuário dos séculos XVI e XVII.',
    horario: 'Área pública, 24h', endereco: 'Bairro do Recife, Recife - PE'
  },
  {
    id: 'rua-bom-jesus', nome: 'Rua do Bom Jesus', cat: 'historia', lat: -8.0628, lng: -34.8712, ic: '🕍',
    desc: 'Rua histórica que abriga a Sinagoga Kahal Zur Israel, a mais antiga das Américas, além de casarios preservados.',
    hist: 'Testemunha da presença holandesa e da comunidade judaica sefardita no Recife do século XVII.',
    horario: 'Sinagoga: consultar horários oficiais', endereco: 'Rua do Bom Jesus, Recife Antigo, Recife - PE'
  },
  {
    id: 'paco-frevo', nome: 'Paço do Frevo', cat: 'cultura', lat: -8.0631, lng: -34.8720, ic: '☂️',
    desc: 'Museu interativo dedicado ao frevo, ritmo e dança símbolo do Carnaval pernambucano, Patrimônio Cultural Imaterial da Humanidade.',
    hist: 'Instalado em um edifício histórico do início do século XX, no antigo Mercado do Bode Antigo.',
    horario: 'Terça a domingo — consultar horário oficial', endereco: 'Praça do Arsenal da Marinha, Recife Antigo, Recife - PE'
  },
  {
    id: 'cais-sertao', nome: 'Museu Cais do Sertão', cat: 'cultura', lat: -8.0645, lng: -34.8715, ic: '🎸',
    desc: 'Museu dedicado à cultura sertaneja nordestina, com destaque para a vida e obra de Luiz Gonzaga.',
    hist: 'Inaugurado em 2014, o museu integra o complexo turístico e cultural do Recife Antigo.',
    horario: 'Terça a domingo — consultar horário oficial', endereco: 'Av. Alfredo Lisboa, Recife Antigo, Recife - PE'
  },
  {
    id: 'casa-cultura', nome: 'Casa da Cultura de Pernambuco', cat: 'cultura', lat: -8.0578, lng: -34.8823, ic: '🎨',
    desc: 'Antiga casa de detenção transformada em centro de artesanato e cultura pernambucana, com dezenas de lojas.',
    hist: 'O prédio, de arquitetura panóptica do século XIX, funcionou como presídio até os anos 1970.',
    horario: 'Diariamente — consultar horário oficial', endereco: 'Rua Floriano Peixoto, s/n, Santo Antônio, Recife - PE'
  },
  {
    id: 'capela-dourada', nome: 'Capela Dourada', cat: 'historia', lat: -8.0596, lng: -34.8798, ic: '✨',
    desc: 'Capela barroca do século XVII revestida em folha de ouro, um dos maiores exemplares do barroco brasileiro.',
    hist: 'Integra o antigo Convento de Santo Antônio, franciscano, um marco da arte colonial em Pernambuco.',
    horario: 'Segunda a sexta — consultar horário oficial', endereco: 'Rua do Imperador Pedro II, Santo Antônio, Recife - PE'
  },
  {
    id: 'basilica-carmo', nome: 'Basílica do Carmo', cat: 'historia', lat: -8.0602, lng: -34.8790, ic: '⛪',
    desc: 'Igreja histórica de arquitetura barroca, importante referência religiosa e arquitetônica do centro do Recife.',
    hist: 'Construída pela Ordem do Carmo, guarda séculos de história religiosa da cidade.',
    horario: 'Consultar horário oficial', endereco: 'Praça do Carmo, Santo Antônio, Recife - PE'
  },
  {
    id: 'praca-republica', nome: 'Praça da República', cat: 'historia', lat: -8.0614, lng: -34.8770, ic: '🌳',
    desc: 'Praça ajardinada cercada por edifícios institucionais, palácios e o Teatro de Santa Isabel.',
    hist: 'Um dos espaços públicos mais nobres do Recife, palco da vida política e cultural da cidade.',
    horario: 'Aberto 24h', endereco: 'Praça da República, Santo Antônio, Recife - PE'
  },
  {
    id: 'teatro-sta-isabel', nome: 'Teatro de Santa Isabel', cat: 'cultura', lat: -8.0617, lng: -34.8766, ic: '🎭',
    desc: 'Teatro histórico de estilo neoclássico, um dos principais palcos culturais de Pernambuco desde o século XIX.',
    hist: 'Inaugurado em 1850, é palco de óperas, concertos, balé e do tradicional concurso de música do Carnaval.',
    horario: 'Consultar programação oficial', endereco: 'Praça da República, Santo Antônio, Recife - PE'
  },
  {
    id: 'palacio-campo', nome: 'Palácio do Campo das Princesas', cat: 'historia', lat: -8.0625, lng: -34.8772, ic: '🏛️',
    desc: 'Sede do governo do Estado de Pernambuco, com fachada e jardins históricos.',
    hist: 'Erguido no século XVIII como convento, foi adaptado para sede do governo provincial no século XIX.',
    horario: 'Visitação: consultar canal oficial', endereco: 'Praça da República, Santo Antônio, Recife - PE'
  },
  {
    id: 'ricardo-brennand', nome: 'Instituto Ricardo Brennand', cat: 'cultura', lat: -8.0430, lng: -34.9490, ic: '🏰',
    desc: 'Complexo cultural com réplica de castelo medieval, acervo de arte holandesa e armaria histórica.',
    hist: 'Um dos museus mais visitados do Nordeste, reúne uma das maiores coleções privadas de arte da América Latina.',
    horario: 'Terça a domingo — consultar horário oficial', endereco: 'Alameda Antônio Brennand, Várzea, Recife - PE'
  },
  {
    id: 'oficina-brennand', nome: 'Oficina Cerâmica Francisco Brennand', cat: 'cultura', lat: -8.0280, lng: -34.9440, ic: '🏺',
    desc: 'Antiga fábrica de cerâmica transformada em galeria a céu aberto com milhares de esculturas do artista.',
    hist: 'Erguida sobre as ruínas de uma antiga olaria, tornou-se um dos ateliês mais visitados do Brasil.',
    horario: 'Segunda a sábado — consultar horário oficial', endereco: 'Propriedade Santos Cosme e Damião, Várzea, Recife - PE'
  },
  {
    id: 'parque-brennand', nome: 'Parque das Esculturas Francisco Brennand', cat: 'cultura', lat: -8.0285, lng: -34.9430, ic: '🗿',
    desc: 'Área verde com esculturas monumentais do artista pernambucano, próxima à Oficina Cerâmica.',
    hist: 'Parte do complexo artístico criado por Francisco Brennand ao longo de décadas.',
    horario: 'Consultar horário oficial', endereco: 'Várzea, Recife - PE'
  },
  {
    id: 'praia-boa-viagem', nome: 'Praia de Boa Viagem', cat: 'praia', lat: -8.1240, lng: -34.8990, ic: '🏖️',
    desc: 'A praia urbana mais famosa do Recife, com orla extensa, calçadão e vista para o mar.',
    hist: 'Desenvolveu-se como bairro turístico e residencial a partir do século XX.',
    horario: 'Área pública — atenção às recomendações de segurança na água', endereco: 'Av. Boa Viagem, Boa Viagem, Recife - PE'
  },
  {
    id: 'parque-dona-lindu', nome: 'Parque Dona Lindu', cat: 'praia', lat: -8.1180, lng: -34.9040, ic: '🌴',
    desc: 'Parque à beira-mar com espaços de lazer, esportes e vista para a orla de Boa Viagem.',
    hist: 'Inaugurado em homenagem a Dona Lindu, mãe do ex-presidente Luiz Inácio Lula da Silva.',
    horario: 'Diariamente, horário diurno recomendado', endereco: 'Av. Boa Viagem, Recife - PE'
  },
  {
    id: 'mercado-sao-jose', nome: 'Mercado de São José', cat: 'compras', lat: -8.0670, lng: -34.8800, ic: '🧺',
    desc: 'Um dos mercados públicos mais antigos do Brasil, com artesanato, ervas, comidas típicas e cultura popular.',
    hist: 'Construído em estrutura de ferro no final do século XIX, é patrimônio histórico do Recife.',
    horario: 'Segunda a sábado — consultar horário oficial', endereco: 'Praça Dom Vital, São José, Recife - PE'
  },
  {
    id: 'mercado-boa-vista', nome: 'Mercado da Boa Vista', cat: 'compras', lat: -8.0600, lng: -34.8830, ic: '🛍️',
    desc: 'Mercado tradicional do bairro da Boa Vista, com comércio popular e produtos regionais.',
    hist: 'Integra a rede histórica de mercados públicos que abasteceram o Recife ao longo dos séculos.',
    horario: 'Consultar horário local', endereco: 'Boa Vista, Recife - PE'
  },
  {
    id: 'forte-cinco-pontas', nome: 'Forte das Cinco Pontas', cat: 'historia', lat: -8.0755, lng: -34.8840, ic: '🏯',
    desc: 'Fortificação histórica que hoje abriga o Museu da Cidade do Recife.',
    hist: 'Erguido originalmente pelos holandeses no século XVII e reconstruído pelos portugueses em formato de estrela.',
    horario: 'Terça a domingo — consultar horário oficial', endereco: 'Praça das Cinco Pontas, São José, Recife - PE'
  },
  {
    id: 'bonecos-gigantes', nome: 'Embaixada dos Bonecos Gigantes', cat: 'cultura', lat: -7.9990, lng: -34.8555, ic: '🎪',
    desc: 'Espaço cultural em Olinda dedicado aos tradicionais bonecos gigantes de Carnaval.',
    hist: 'Preserva e expõe bonecos centenários que desfilam no Carnaval de Olinda.',
    horario: 'Consultar horário oficial', endereco: 'Olinda - PE'
  },
];

const CATEGORIAS_GUIA = ['historia', 'praia', 'cultura', 'gastronomia', 'compras', 'fotos', 'familia'];

const HISTORIA = [
  { ano: 'Séc. XVI', titulo: 'Formação do povoado', texto: 'Recife nasce como porto de escoamento de açúcar da vila de Olinda, entre rios e ilhas, dando origem ao nome que remete aos recifes de arenito da costa.' },
  { ano: '1630–1654', titulo: 'Período holandês', texto: 'Durante a ocupação neerlandesa, Maurício de Nassau governa a região e planeja Mauritsstad, com pontes, urbanismo e tolerância religiosa inéditos para a época.' },
  { ano: 'Séc. XVII–XVIII', titulo: 'Engenhos e comércio', texto: 'A economia açucareira dos engenhos movimenta o porto do Recife, consolidando a cidade como polo comercial do Atlântico.' },
  { ano: 'Séc. XIX', titulo: 'Pontes e desenvolvimento urbano', texto: 'Recife se expande sobre rios e ilhas, ganhando pontes, praças e edifícios que ainda hoje marcam a paisagem do centro histórico.' },
  { ano: 'Séc. XX', titulo: 'Patrimônio e cultura popular', texto: 'Frevo, maracatu e o Carnaval de rua consolidam a identidade cultural da cidade, hoje reconhecida internacionalmente.' },
  { ano: 'Atualidade', titulo: 'Recife turístico', texto: 'Museus, orla de Boa Viagem, Recife Antigo e a gastronomia pernambucana fazem da cidade um dos principais destinos do Nordeste brasileiro.' },
];

const SAFETY_TIPS = [
  { ic: '💍', pt: 'Evite ostentar objetos de alto valor, como joias e eletrônicos, em locais públicos.' },
  { ic: '📱', pt: 'Mantenha celular e carteira guardados em locais seguros, longe do alcance fácil.' },
  { ic: '👀', pt: 'Em locais movimentados, fique atento aos seus pertences o tempo todo.' },
  { ic: '💡', pt: 'Prefira circular por locais movimentados e bem iluminados, especialmente à noite.' },
  { ic: '🚕', pt: 'Utilize transporte oficial ou aplicativos e serviços confiáveis.' },
  { ic: '🙅', pt: 'Evite aceitar ajuda de desconhecidos em situações suspeitas.' },
  { ic: '📄', pt: 'Em caso de perda ou furto de documentos, procure orientação das autoridades.' },
  { ic: '🛑', pt: 'Não reaja a uma abordagem criminosa; priorize sua integridade física.' },
  { ic: '🗺️', pt: 'Antes de sair, informe-se sobre o destino e o trajeto que vai percorrer.' },
  { ic: '☁️', pt: 'Mantenha uma cópia digital segura dos seus documentos importantes.' },
];

const EMERGENCY_SCENARIOS = [
  { ic: '🎒', tit: 'Furto', texto: 'Dirija-se a um local seguro, evite confronto e registre um Boletim de Ocorrência na delegacia mais próxima ou pelo canal oficial de atendimento.' },
  { ic: '⚠️', tit: 'Roubo', texto: 'Priorize sua segurança, não reaja fisicamente e acione a Polícia Militar pelo 190 assim que estiver em local seguro.' },
  { ic: '❓', tit: 'Pessoa desaparecida', texto: 'Acione imediatamente a Polícia Militar (190) ou a delegacia mais próxima, informando características e último local visto.' },
  { ic: '🚗', tit: 'Acidente', texto: 'Sinalize o local se for seguro, acione o SAMU (192) em caso de feridos e a Polícia Militar (190) para registro.' },
  { ic: '🏥', tit: 'Emergência médica', texto: 'Ligue imediatamente para o SAMU (192) e mantenha a calma até a chegada do socorro.' },
  { ic: '🔥', tit: 'Incêndio', texto: 'Afaste-se do local e acione o Corpo de Bombeiros (193) imediatamente.' },
  { ic: '📇', tit: 'Perda de documentos', texto: 'Registre um Boletim de Ocorrência e procure o consulado do seu país (se estrangeiro) e a Polícia Civil.' },
  { ic: '🚨', tit: 'Situação de risco', texto: 'Procure um local público e seguro (comércio, posto policial) e acione o serviço de emergência adequado.' },
];

const TRANSPORT_INFO = [
  { ic: '🚇', tit: 'Metrô', texto: 'O Metrô do Recife (Metrorec/CBTU) liga a área central a Jaboatão dos Guararapes e Camaragibe.' },
  { ic: '🚌', tit: 'Ônibus', texto: 'Rede gerenciada pelo Grande Recife Consórcio de Transporte, cobrindo toda a Região Metropolitana.' },
  { ic: '🚕', tit: 'Táxi', texto: 'Disponível em pontos fixos, aeroporto e por chamada telefônica ou aplicativo.' },
  { ic: '📲', tit: 'Aplicativos', texto: 'Aplicativos de transporte por app são amplamente utilizados e oferecem opção prática para turistas.' },
  { ic: '🚲', tit: 'Bicicleta', texto: 'Recife conta com ciclofaixas e sistemas de bicicletas compartilhadas em diversas áreas.' },
  { ic: '🚶', tit: 'Caminhada', texto: 'O centro histórico e a orla são bem servidos por calçadas, ideais para passeios a pé.' },
  { ic: '🚗', tit: 'Carro', texto: 'Estacionamentos pagos estão disponíveis nas principais áreas turísticas e comerciais.' },
];

const CHECKLIST_ITENS = [
  'Conferi o endereço do destino',
  'Tenho meus documentos',
  'Meu celular está carregado',
  'Tenho acesso a um meio de transporte',
  'Sei como retornar ao hotel',
  'Conheço os números de emergência',
  'Estou levando somente o necessário',
  'Conheço as orientações de segurança',
];

const GUIA_TURISTA = [
  { cat: 'historia', ic: '🏛️', tit: 'Centro histórico do Recife', desc: 'Ruas, igrejas e casarios que contam a história colonial e holandesa da cidade.' },
  { cat: 'praia', ic: '🏖️', tit: 'Boa Viagem e orla', desc: 'A praia mais famosa da cidade, com calçadão, gastronomia e vista para o mar.' },
  { cat: 'cultura', ic: '☂️', tit: 'Frevo e museus', desc: 'Do Paço do Frevo aos museus de arte, a cultura pernambucana em suas várias formas.' },
  { cat: 'gastronomia', ic: '🍽️', tit: 'Comida pernambucana', desc: 'Tapioca, bolo de rolo, caranguejo e a rica culinária regional em restaurantes e mercados.' },
  { cat: 'compras', ic: '🛍️', tit: 'Mercados e artesanato', desc: 'Mercado de São José e Casa da Cultura reúnem artesanato típico e produtos locais.' },
  { cat: 'fotos', ic: '📸', tit: 'Cenários fotográficos', desc: 'Recife Antigo, pontes históricas e a orla oferecem cenários marcantes para fotografia.' },
  { cat: 'familia', ic: '👨‍👩‍👧‍👦', tit: 'Passeios em família', desc: 'Parque Dona Lindu, museus interativos e praças arborizadas para todas as idades.' },
];

/* Motivo radial inspirado na sombrinha de frevo, usado como textura decorativa */
function raysSVG(color) {
  let rays = '';
  for (let i = 0; i < 24; i++) {
    const a = (i * 15) * Math.PI / 180;
    const x2 = 450 + 430 * Math.cos(a), y2 = 430 * Math.sin(a);
    rays += `<line x1="450" y1="0" x2="${x2.toFixed(1)}" y2="${y2.toFixed(1)}" stroke="${color}" stroke-width="${i % 2 === 0 ? 3 : 1.4}"/>`;
  }
  const svg = `<svg xmlns='http://www.w3.org/2000/svg' width='900' height='450' viewBox='0 0 900 450'><g transform='translate(0,0)'>${rays}</g></svg>`;
  return "url(\"data:image/svg+xml;utf8," + encodeURIComponent(svg) + "\")";
}

/* ---------------- BRASÃO (placeholder shield SVG) ---------------- */
const BRASAO_SVG = `
<svg width="120" height="140" viewBox="0 0 120 140" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Brasão do BPTur PMPE (ilustrativo)">
  <defs>
    <linearGradient id="shieldBlue" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#1E5599"/>
      <stop offset="100%" stop-color="#0A2647"/>
    </linearGradient>
  </defs>
  <path d="M60 2 L114 20 V66 C114 100 92 124 60 138 C28 124 6 100 6 66 V20 Z" fill="url(#shieldBlue)" stroke="#D6A419" stroke-width="4"/>
  <path d="M60 12 L104 27 V65 C104 93 86 113 60 125 C34 113 16 93 16 65 V27 Z" fill="none" stroke="#F0C94A" stroke-width="1.5" opacity=".6"/>
  <circle cx="60" cy="54" r="22" fill="#F6F5F1" opacity=".95"/>
  <path d="M60 36 L67 50 H53 Z" fill="#C2172B"/>
  <rect x="52" y="50" width="16" height="20" rx="2" fill="#0A2647"/>
  <path d="M38 88 Q60 70 82 88" stroke="#C2172B" stroke-width="4" fill="none" stroke-linecap="round"/>
  <path d="M34 100 Q60 118 86 100" stroke="#F0C94A" stroke-width="3" fill="none" stroke-linecap="round"/>
  <text x="60" y="132" text-anchor="middle" font-family="IBM Plex Mono, monospace" font-size="9" fill="#F6F5F1" letter-spacing="1">BPTUR·PE</text>
</svg>`;

/* ---------------- APP ---------------- */

export default {

  data() {
    return {
      lang: 'pt',
      langs: I18N,
      langMenuOpen: false,
      navOpen: false,
      fontScale: 1,
      contraste: false,
      pois: POIS,
      poiQuery: '',
      selectedPoi: null,
      map: null,
      markers: {},
      globalSearch: '',
      globalSearchOpen: false,
      tlOpenIndex: 0,
      accOpenIndex: null,
      wannaSel: null,
      checklist: CHECKLIST_ITENS.map(t => ({ texto: t, feito: false })),
      helpOpen: false,
      helpScreen: 'menu',
      guideFilter: 'todos',
      routeFrom: '', routeTo: '', routeMode: 'driving',
      brasao: BRASAO_SVG,
      raysBg: raysSVG('#F0C94A'),
      categoriasGuia: CATEGORIAS_GUIA,
      guiaTurista: GUIA_TURISTA,
      historia: HISTORIA,
      safetyTips: SAFETY_TIPS,
      emergencyScenarios: EMERGENCY_SCENARIOS,
      transportInfo: TRANSPORT_INFO,
    }
  },
  computed: {
    t() { return I18N[this.lang]; },
    filteredPois() {
      const q = this.poiQuery.trim().toLowerCase();
      if (!q) return this.pois;
      return this.pois.filter(p => p.nome.toLowerCase().includes(q));
    },
    globalResults() {
      const q = this.globalSearch.trim().toLowerCase();
      if (!q) return [];
      return this.pois.filter(p => p.nome.toLowerCase().includes(q) || p.desc.toLowerCase().includes(q)).slice(0, 8);
    },
    checklistDone() { return this.checklist.filter(i => i.feito).length; },
    checklistPct() { return Math.round(this.checklistDone / this.checklist.length * 100); },
    guiaFiltrado() {
      if (this.guideFilter === 'todos') return this.guiaTurista;
      return this.guiaTurista.filter(g => g.cat === this.guideFilter);
    },
  },
  methods: {
    setLang(l) { this.lang = l; this.langMenuOpen = false; document.documentElement.lang = l === 'pt' ? 'pt-BR' : l; },
    toggleFont(dir) {
      this.fontScale = Math.min(1.25, Math.max(0.9, +(this.fontScale + dir * 0.1).toFixed(2)));
      document.documentElement.style.setProperty('--font-scale', this.fontScale);
    },
    toggleContraste() {
      this.contraste = !this.contraste;
      document.body.classList.toggle('contraste', this.contraste);
    },
    initMap() {
      this.map = L.map('map', { scrollWheelZoom: false }).setView([-8.063, -34.878], 13);
      L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        maxZoom: 19, attribution: '&copy; OpenStreetMap contributors'
      }).addTo(this.map);
      const icon = L.divIcon({
        className: '', html: '<div style="background:#C2172B;width:16px;height:16px;border-radius:50% 50% 50% 0;transform:rotate(-45deg);border:2px solid #fff;box-shadow:0 2px 6px rgba(0,0,0,.4)"></div>',
        iconSize: [16, 16], iconAnchor: [8, 16]
      });
      this.pois.forEach(p => {
        const m = L.marker([p.lat, p.lng], { icon }).addTo(this.map);
        m.on('click', () => this.selectPoi(p));
        this.markers[p.id] = m;
      });
    },
    selectPoi(p) {
      this.selectedPoi = p;
      if (this.map) {
        this.map.flyTo([p.lat, p.lng], 15, { duration: .6 });
      }
      this.$nextTick(() => {
        const el = document.getElementById('poi-detail-panel');
        if (el && window.innerWidth < 980) el.scrollIntoView({ behavior: 'smooth', block: 'start' });
      });
    },
    focusExplore() {
      document.getElementById('explorar')?.scrollIntoView({ behavior: 'smooth' });
    },
    directionsUrl(p) {
      return `https://www.google.com/maps/dir/?api=1&destination=${p.lat},${p.lng}`;
    },
    mapUrl(p) {
      return `https://www.google.com/maps/search/?api=1&query=${p.lat},${p.lng}`;
    },
    traceRoute() {
      if (!this.routeTo) return;
      const origin = this.routeFrom ? encodeURIComponent(this.routeFrom) : '';
      const dest = encodeURIComponent(this.routeTo);
      const modeMap = { driving: 'driving', walking: 'walking', transit: 'transit', bicycling: 'bicycling' };
      let url = `https://www.google.com/maps/dir/?api=1&destination=${dest}&travelmode=${modeMap[this.routeMode]}`;
      if (origin) url += `&origin=${origin}`;
      window.open(url, '_blank');
    },
    toggleTl(i) { this.tlOpenIndex = this.tlOpenIndex === i ? -1 : i; },
    toggleAcc(i) { this.accOpenIndex = this.accOpenIndex === i ? null : i; },
    selectWanna(key) {
      this.wannaSel = key;
      this.$nextTick(() => {
        document.getElementById('wanna-result')?.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
      });
    },
    wannaMap() {
      return {
        history: { cat: 'historia', label: this.t.wannaHistory },
        beach: { cat: 'praia', label: this.t.wannaBeach },
        culture: { cat: 'cultura', label: this.t.wannaCulture },
        food: { cat: 'gastronomia', label: this.t.wannaFood },
        photo: { cat: 'fotos', label: this.t.wannaPhoto },
        shop: { cat: 'compras', label: this.t.wannaShop },
        safety: { cat: 'seguranca', label: this.t.wannaSafety },
      };
    },
    wannaItems() {
      if (!this.wannaSel) return [];
      const map = this.wannaMap();
      const sel = map[this.wannaSel];
      if (!sel) return [];
      if (sel.cat === 'seguranca') return null; // handled specially
      const poiMatches = this.pois.filter(p => p.cat === sel.cat).slice(0, 5).map(p => p.nome);
      const guideMatches = this.guiaTurista.filter(g => g.cat === sel.cat).map(g => g.tit);
      return [...new Set([...poiMatches, ...guideMatches])];
    },
    doGlobalSearch() { this.globalSearchOpen = this.globalSearch.trim().length > 0; },
    goToPoi(p) {
      this.globalSearch = ''; this.globalSearchOpen = false;
      document.getElementById('explorar')?.scrollIntoView({ behavior: 'smooth' });
      setTimeout(() => this.selectPoi(p), 400);
    },
    openHelp() { this.helpOpen = true; this.helpScreen = 'menu'; },
    closeHelp() { this.helpOpen = false; },
    goHelp(scr) { this.helpScreen = scr; },
  },
  mounted() {
    document.body.classList.toggle('contraste', this.contraste);
    this.$nextTick(() => this.initMap());
    document.addEventListener('click', (e) => {
      if (!e.target.closest('.lang-select')) this.langMenuOpen = false;
    });
  }
}

</script>

<style>
:root {
  --azul-profundo: #0A2647;
  --azul-medio: #123A6B;
  --azul-claro: #1E5599;
  --vermelho: #C2172B;
  --vermelho-escuro: #8F1120;
  --dourado: #D6A419;
  --dourado-claro: #F0C94A;
  --branco: #FFFFFF;
  --off-white: #F6F5F1;
  --cinza-texto: #20242B;
  --cinza-medio: #5B6472;
  --cinza-borda: #DCDFE4;
  --sombra: 0 8px 30px rgba(10, 38, 71, .14);
  --raio: 14px;
  --serif: 'Fraunces', Georgia, serif;
  --sans: 'Inter', -apple-system, sans-serif;
  --mono: 'IBM Plex Mono', monospace;
  --font-scale: 1;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: var(--sans);
  color: var(--cinza-texto);
  background: var(--off-white);
  font-size: calc(16px * var(--font-scale));
  line-height: 1.55;
}

body.contraste {
  --off-white: #000000;
  --cinza-texto: #FFFFFF;
  --cinza-medio: #E9E9E9;
  --branco: #0B0B0B;
  --cinza-borda: #666;
}

img {
  max-width: 100%;
  display: block;
}

a {
  color: inherit;
}

h1,
h2,
h3,
h4 {
  font-family: var(--serif);
  font-weight: 600;
  margin: 0 0 .5em;
  line-height: 1.15;
  color: var(--azul-profundo);
}

body.contraste h1,
body.contraste h2,
body.contraste h3,
body.contraste h4 {
  color: var(--dourado-claro);
}

p {
  margin: 0 0 1em;
  color: var(--cinza-medio);
}

body.contraste p {
  color: #F1F1F1;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
}

.eyebrow {
  font-family: var(--mono);
  font-size: .72rem;
  letter-spacing: .14em;
  text-transform: uppercase;
  color: var(--vermelho);
  font-weight: 500;
  margin-bottom: 10px;
  display: inline-flex;
  align-items: center;
  gap: 8px;
}

.eyebrow::before {
  content: "";
  width: 22px;
  height: 2px;
  background: var(--dourado);
  display: inline-block;
}

section {
  padding: 88px 0;
  position: relative;
}

.section-head {
  max-width: 640px;
  margin-bottom: 48px;
}

.section-head.center {
  margin-left: auto;
  margin-right: auto;
  text-align: center;
}

:focus-visible {
  outline: 3px solid var(--dourado);
  outline-offset: 3px;
}

button {
  font-family: var(--sans);
  cursor: pointer;
}

.skip-link {
  position: absolute;
  left: -999px;
  top: 0;
  background: var(--azul-profundo);
  color: #fff;
  padding: 12px 20px;
  z-index: 9999;
  border-radius: 0 0 8px 0;
}

.skip-link:focus {
  left: 0;
}

/* ---------- BRASÃO PLACEHOLDER ---------- */
.brasao {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  filter: drop-shadow(0 3px 8px rgba(0, 0, 0, .25));
}

.brasao svg {
  display: block;
}

/* ---------- ACCESSIBILITY BAR ---------- */
.a11y-bar {
  background: var(--azul-profundo);
  color: #cfe0f5;
  font-size: .78rem;
}

.a11y-bar .container {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: 14px;
  padding: 6px 24px;
  flex-wrap: wrap;
}

.a11y-bar button {
  background: none;
  border: 1px solid rgba(255, 255, 255, .3);
  color: #fff;
  border-radius: 6px;
  padding: 4px 9px;
  font-size: .75rem;
  display: inline-flex;
  align-items: center;
  gap: 5px;
}

.a11y-bar button:hover {
  border-color: var(--dourado);
}

.a11y-bar button[aria-pressed="true"] {
  background: var(--dourado);
  color: var(--azul-profundo);
  border-color: var(--dourado);
  font-weight: 700;
}

/* ---------- HEADER ---------- */
header.site {
  position: sticky;
  top: 0;
  z-index: 500;
  background: rgba(10, 38, 71, .97);
  backdrop-filter: blur(6px);
  border-bottom: 3px solid var(--dourado);
}

.header-row {
  display: flex;
  align-items: center;
  gap: 20px;
  padding: 12px 24px;
  max-width: 1180px;
  margin: 0 auto;
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
  text-decoration: none;
  flex-shrink: 0;
}

.brand-text {
  line-height: 1.1;
}

.brand-text strong {
  display: block;
  color: #fff;
  font-family: var(--serif);
  font-size: 1.1rem;
  font-weight: 700;
  letter-spacing: .01em;
}

.brand-text span {
  display: block;
  color: var(--dourado-claro);
  font-family: var(--mono);
  font-size: .62rem;
  letter-spacing: .12em;
  text-transform: uppercase;
  margin-top: 2px;
}

nav.main {
  display: flex;
  gap: 2px;
  margin-left: 12px;
  flex: 1;
  flex-wrap: wrap;
}

nav.main a {
  color: #dce6f4;
  text-decoration: none;
  font-size: .87rem;
  font-weight: 500;
  padding: 10px 12px;
  border-radius: 8px;
  white-space: nowrap;
}

nav.main a:hover {
  background: rgba(255, 255, 255, .08);
  color: #fff;
}

.header-actions {
  display: flex;
  align-items: center;
  gap: 10px;
}

.lang-select {
  position: relative;
}

.lang-btn {
  background: rgba(255, 255, 255, .08);
  border: 1px solid rgba(255, 255, 255, .25);
  color: #fff;
  padding: 8px 10px;
  border-radius: 8px;
  font-size: .82rem;
  display: flex;
  align-items: center;
  gap: 6px;
}

.lang-menu {
  position: absolute;
  right: 0;
  top: calc(100% + 8px);
  background: #fff;
  border-radius: 10px;
  box-shadow: var(--sombra);
  overflow: hidden;
  min-width: 170px;
  z-index: 50;
}

.lang-menu button {
  display: flex;
  width: 100%;
  align-items: center;
  gap: 10px;
  padding: 10px 14px;
  background: none;
  border: none;
  text-align: left;
  font-size: .85rem;
  color: var(--cinza-texto);
}

.lang-menu button:hover {
  background: var(--off-white);
}

.lang-menu button[aria-current="true"] {
  font-weight: 700;
  color: var(--azul-profundo);
}

.btn-emergencia {
  background: var(--vermelho);
  color: #fff;
  border: none;
  padding: 10px 16px;
  border-radius: 8px;
  font-weight: 700;
  font-size: .85rem;
  display: flex;
  align-items: center;
  gap: 6px;
  text-decoration: none;
  letter-spacing: .02em;
}

.btn-emergencia:hover {
  background: var(--vermelho-escuro);
}

.burger {
  display: none;
  background: none;
  border: 1px solid rgba(255, 255, 255, .3);
  border-radius: 8px;
  color: #fff;
  padding: 8px 10px;
}

@media(max-width:980px) {
  nav.main {
    display: none;
    width: 100%;
    flex-direction: column;
    order: 5;
    background: var(--azul-medio);
    margin: 10px -24px -12px;
    padding: 8px 14px 14px;
  }

  nav.main.open {
    display: flex;
  }

  nav.main a {
    padding: 12px 10px;
    border-bottom: 1px solid rgba(255, 255, 255, .08);
    border-radius: 0;
  }

  .header-row {
    flex-wrap: wrap;
  }

  .burger {
    display: inline-flex;
  }

  .brand-text strong {
    font-size: .95rem;
  }
}

/* ---------- HERO ---------- */
.hero {
  position: relative;
  background: radial-gradient(circle at 18% 20%, var(--azul-claro), var(--azul-profundo) 55%, #071c37 100%);
  color: #fff;
  padding: 96px 0 64px;
  overflow: hidden;
}

.hero::before {
  content: "";
  position: absolute;
  inset: 0;
  opacity: .16;
  pointer-events: none;
  background-image: var(--rays-svg);
  background-repeat: no-repeat;
  background-position: 110% -10%;
  background-size: 900px;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.15fr .85fr;
  gap: 56px;
  align-items: center;
  position: relative;
  z-index: 2;
}

.hero-eyebrow {
  font-family: var(--mono);
  font-size: .75rem;
  letter-spacing: .16em;
  text-transform: uppercase;
  color: var(--dourado-claro);
  margin-bottom: 18px;
  display: flex;
  align-items: center;
  gap: 10px;
}

.hero h1 {
  color: #fff;
  font-size: clamp(2.4rem, 4.6vw, 3.6rem);
  margin-bottom: 14px;
}

.hero h1 em {
  font-style: normal;
  color: var(--dourado-claro);
}

.hero p.lead {
  color: #d9e4f4;
  font-size: 1.14rem;
  max-width: 520px;
  margin-bottom: 32px;
}

.hero-ctas {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
}

.btn {
  padding: 14px 26px;
  border-radius: 9px;
  font-weight: 700;
  font-size: .94rem;
  border: 2px solid transparent;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 8px;
  transition: transform .15s;
}

.btn:hover {
  transform: translateY(-2px);
}

.btn-gold {
  background: var(--dourado);
  color: var(--azul-profundo);
}

.btn-gold:hover {
  background: var(--dourado-claro);
}

.btn-outline-light {
  border-color: rgba(255, 255, 255, .6);
  color: #fff;
}

.btn-outline-light:hover {
  background: rgba(255, 255, 255, .12);
}

.hero-brasao-wrap {
  display: flex;
  justify-content: center;
  position: relative;
  z-index: 2;
}

.hero-brasao-card {
  background: rgba(255, 255, 255, .06);
  border: 1px solid rgba(255, 255, 255, .18);
  border-radius: 28px;
  padding: 38px;
  text-align: center;
  backdrop-filter: blur(3px);
}

.hero-brasao-card small {
  display: block;
  margin-top: 16px;
  color: #b9c9df;
  font-size: .72rem;
  letter-spacing: .05em;
}

/* quick access */
.quick-access {
  margin-top: 64px;
  position: relative;
  z-index: 2;
}

.quick-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
}

.qa-card {
  background: rgba(255, 255, 255, .07);
  border: 1px solid rgba(255, 255, 255, .14);
  border-radius: 14px;
  padding: 18px 16px;
  text-decoration: none;
  color: #fff;
  transition: .18s;
}

.qa-card:hover {
  background: rgba(255, 255, 255, .15);
  transform: translateY(-3px);
}

.qa-card .ic {
  font-size: 1.5rem;
  display: block;
  margin-bottom: 8px;
}

.qa-card b {
  display: block;
  font-size: .86rem;
  font-weight: 600;
}

@media(max-width:900px) {
  .hero-grid {
    grid-template-columns: 1fr;
  }

  .quick-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .hero-brasao-wrap {
    order: -1;
  }
}

/* ---------- WHERE DO YOU WANT TO GO ---------- */
.wanna-go {
  background: var(--branco);
}

.wanna-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 14px;
}

.wanna-btn {
  background: var(--off-white);
  border: 1.5px solid var(--cinza-borda);
  border-radius: 14px;
  padding: 22px 16px;
  text-align: center;
  font-weight: 600;
  color: var(--azul-profundo);
}

.wanna-btn .ic {
  font-size: 1.8rem;
  display: block;
  margin-bottom: 10px;
}

.wanna-btn:hover,
.wanna-btn.ativo {
  border-color: var(--dourado);
  background: #fff7e4;
}

.wanna-result {
  margin-top: 28px;
  padding: 22px;
  border-radius: 14px;
  background: var(--off-white);
  border-left: 4px solid var(--dourado);
}

.wanna-result h4 {
  margin-bottom: 8px;
}

.wanna-result ul {
  margin: 0;
  padding-left: 20px;
  color: var(--cinza-medio);
}

@media(max-width:900px) {
  .wanna-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* ---------- CARDS GENERIC ---------- */
.card {
  background: var(--branco);
  border: 1px solid var(--cinza-borda);
  border-radius: var(--raio);
  padding: 24px;
}

.tag {
  display: inline-block;
  font-family: var(--mono);
  font-size: .68rem;
  letter-spacing: .08em;
  text-transform: uppercase;
  background: #eef2f8;
  color: var(--azul-medio);
  padding: 4px 9px;
  border-radius: 6px;
}

/* ---------- SEARCH BAR ---------- */
.search-wrap {
  background: var(--azul-profundo);
  padding: 40px 0;
}

.search-box {
  display: flex;
  gap: 10px;
  background: #fff;
  border-radius: 12px;
  padding: 8px;
  box-shadow: var(--sombra);
  max-width: 720px;
  margin: 0 auto;
}

.search-box input {
  flex: 1;
  border: none;
  padding: 12px 14px;
  font-size: 1rem;
  font-family: var(--sans);
  border-radius: 8px;
}

.search-box input:focus {
  outline: 2px solid var(--dourado);
}

.search-box button {
  background: var(--vermelho);
  color: #fff;
  border: none;
  padding: 0 22px;
  border-radius: 8px;
  font-weight: 700;
}

.search-title {
  text-align: center;
  color: #fff;
  margin-bottom: 16px;
  font-family: var(--serif);
  font-size: 1.3rem;
}

.search-results {
  max-width: 720px;
  margin: 16px auto 0;
  display: grid;
  gap: 8px;
}

.search-results a {
  background: rgba(255, 255, 255, .08);
  color: #fff;
  text-decoration: none;
  padding: 10px 14px;
  border-radius: 8px;
  font-size: .88rem;
  display: flex;
  justify-content: space-between;
}

.search-results a:hover {
  background: rgba(255, 255, 255, .18);
}

/* ---------- EXPLORE / MAP ---------- */
.explore-layout {
  display: grid;
  grid-template-columns: 340px 1fr;
  gap: 24px;
  align-items: start;
}

.poi-list {
  max-height: 640px;
  overflow-y: auto;
  border: 1px solid var(--cinza-borda);
  border-radius: var(--raio);
  background: #fff;
}

.poi-filter {
  padding: 14px;
  border-bottom: 1px solid var(--cinza-borda);
}

.poi-filter input {
  width: 100%;
  padding: 9px 12px;
  border-radius: 8px;
  border: 1px solid var(--cinza-borda);
  font-size: .9rem;
}

.poi-item {
  width: 100%;
  text-align: left;
  background: none;
  border: none;
  border-bottom: 1px solid var(--cinza-borda);
  padding: 14px 16px;
  display: flex;
  gap: 10px;
  align-items: flex-start;
}

.poi-item:hover,
.poi-item.ativo {
  background: var(--off-white);
}

.poi-item .dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: var(--vermelho);
  margin-top: 6px;
  flex-shrink: 0;
}

.poi-item b {
  display: block;
  font-size: .9rem;
  color: var(--azul-profundo);
}

.poi-item small {
  color: var(--cinza-medio);
  font-size: .76rem;
}

#map {
  height: 640px;
  border-radius: var(--raio);
  border: 1px solid var(--cinza-borda);
  z-index: 1;
}

.poi-card-detail {
  margin-top: 16px;
}

.poi-photo {
  height: 170px;
  border-radius: 12px;
  background: linear-gradient(135deg, var(--azul-claro), var(--azul-profundo));
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 3rem;
  color: rgba(255, 255, 255, .85);
  margin-bottom: 16px;
}

.poi-meta {
  display: grid;
  gap: 8px;
  font-size: .86rem;
  margin: 14px 0;
}

.poi-meta div {
  display: flex;
  gap: 8px;
}

.poi-meta .k {
  color: var(--cinza-medio);
  min-width: 96px;
  font-weight: 600;
}

.poi-actions {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}

.btn-sm {
  padding: 9px 16px;
  border-radius: 8px;
  font-size: .82rem;
  font-weight: 700;
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: 6px;
}

.btn-navy {
  background: var(--azul-profundo);
  color: #fff;
}

.btn-navy:hover {
  background: var(--azul-medio);
}

.btn-ghost {
  background: none;
  border: 1.5px solid var(--cinza-borda);
  color: var(--cinza-texto);
}

@media(max-width:980px) {
  .explore-layout {
    grid-template-columns: 1fr;
  }

  #map {
    height: 380px;
  }

  .poi-list {
    max-height: 320px;
  }
}

/* ---------- TIMELINE ---------- */
.timeline {
  display: flex;
  flex-direction: column;
  gap: 0;
  border-left: 3px solid var(--dourado);
  margin-left: 10px;
}

.tl-item {
  position: relative;
  padding: 0 0 34px 30px;
}

.tl-item::before {
  content: "";
  position: absolute;
  left: -9px;
  top: 2px;
  width: 15px;
  height: 15px;
  border-radius: 50%;
  background: var(--azul-profundo);
  border: 3px solid var(--dourado);
}

.tl-item button.tl-head {
  background: none;
  border: none;
  text-align: left;
  width: 100%;
  padding: 0;
}

.tl-year {
  font-family: var(--mono);
  color: var(--vermelho);
  font-size: .78rem;
  font-weight: 600;
  letter-spacing: .05em;
}

.tl-item h3 {
  margin: 4px 0 0;
  font-size: 1.15rem;
}

.tl-body {
  max-height: 0;
  overflow: hidden;
  transition: max-height .3s ease;
}

.tl-item.aberto .tl-body {
  max-height: 260px;
}

.tl-body p {
  margin-top: 10px;
}

/* ---------- SAFETY ---------- */
.safety-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.safety-card {
  display: flex;
  gap: 12px;
  padding: 18px;
  background: #fff;
  border: 1px solid var(--cinza-borda);
  border-radius: 12px;
}

.safety-card .ic {
  font-size: 1.4rem;
  flex-shrink: 0;
}

.safety-card p {
  margin: 0;
  font-size: .89rem;
  color: var(--cinza-texto);
}

@media(max-width:900px) {
  .safety-grid {
    grid-template-columns: 1fr 1fr;
  }
}

@media(max-width:600px) {
  .safety-grid {
    grid-template-columns: 1fr;
  }
}

.accordion {
  border: 1px solid var(--cinza-borda);
  border-radius: 12px;
  overflow: hidden;
  background: #fff;
}

.acc-item {
  border-bottom: 1px solid var(--cinza-borda);
}

.acc-item:last-child {
  border-bottom: none;
}

.acc-head {
  width: 100%;
  background: none;
  border: none;
  padding: 16px 18px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 700;
  font-size: .95rem;
  color: var(--azul-profundo);
  text-align: left;
}

.acc-head:hover {
  background: var(--off-white);
}

.acc-body {
  max-height: 0;
  overflow: hidden;
  transition: max-height .25s ease;
  padding: 0 18px;
}

.acc-item.aberto .acc-body {
  max-height: 200px;
  padding-bottom: 16px;
}

.acc-body p {
  margin: 0;
  font-size: .88rem;
}

/* ---------- EMERGENCY ---------- */
.emergencia-section {
  background: linear-gradient(180deg, #fff, #fff5f5 60%);
}

.emg-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
  margin-bottom: 16px;
}

.emg-card {
  background: #fff;
  border: 2px solid var(--cinza-borda);
  border-radius: 14px;
  padding: 22px;
  text-align: center;
  text-decoration: none;
  color: var(--cinza-texto);
  transition: .15s;
}

.emg-card:hover {
  border-color: var(--vermelho);
  transform: translateY(-3px);
}

.emg-card .ic {
  font-size: 2rem;
}

.emg-card .num {
  font-family: var(--mono);
  font-size: 1.7rem;
  font-weight: 700;
  color: var(--vermelho);
  margin: 6px 0;
}

.emg-card b {
  display: block;
  font-size: .85rem;
  color: var(--azul-profundo);
}

.emg-note {
  background: var(--azul-profundo);
  color: #fff;
  padding: 16px 20px;
  border-radius: 12px;
  font-size: .9rem;
  display: flex;
  gap: 10px;
  align-items: center;
  margin: 24px 0 40px;
}

.bptur-contact {
  background: #fff;
  border: 1px solid var(--cinza-borda);
  border-radius: var(--raio);
  padding: 28px;
}

.bptur-contact-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16px;
  margin-top: 18px;
}

.info-row {
  display: flex;
  gap: 10px;
  font-size: .9rem;
  padding: 10px 0;
  border-bottom: 1px dashed var(--cinza-borda);
}

.info-row .k {
  min-width: 130px;
  font-weight: 700;
  color: var(--azul-profundo);
}

.info-row .v.indisponivel {
  color: var(--cinza-medio);
  font-style: italic;
}

@media(max-width:900px) {
  .emg-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .bptur-contact-grid {
    grid-template-columns: 1fr;
  }
}

/* ---------- INSTITUTIONAL ---------- */
.inst-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 48px;
  align-items: center;
}

.inst-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 14px;
  margin-top: 24px;
}

.inst-stat {
  background: var(--off-white);
  border-radius: 12px;
  padding: 16px;
  text-align: center;
}

.inst-stat b {
  display: block;
  font-family: var(--serif);
  font-size: 1.5rem;
  color: var(--azul-profundo);
}

.inst-stat span {
  font-size: .72rem;
  color: var(--cinza-medio);
}

.gallery {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-top: 20px;
}

.gallery-item {
  aspect-ratio: 4/3;
  border-radius: 12px;
  background: linear-gradient(135deg, var(--azul-medio), var(--azul-profundo));
  display: flex;
  align-items: center;
  justify-content: center;
  color: rgba(255, 255, 255, .8);
  font-size: 1.6rem;
  position: relative;
  overflow: hidden;
}

.gallery-item span {
  position: absolute;
  bottom: 6px;
  left: 8px;
  right: 8px;
  font-size: .62rem;
  font-family: var(--mono);
  color: #fff;
  background: rgba(0, 0, 0, .35);
  padding: 3px 6px;
  border-radius: 4px;
}

@media(max-width:900px) {
  .inst-layout {
    grid-template-columns: 1fr;
  }

  .gallery {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* ---------- GETTING THERE ---------- */
.route-form {
  background: #fff;
  border: 1px solid var(--cinza-borda);
  border-radius: var(--raio);
  padding: 28px;
  display: grid;
  gap: 14px;
  max-width: 640px;
}

.route-form label {
  font-size: .8rem;
  font-weight: 700;
  color: var(--azul-profundo);
  margin-bottom: 4px;
  display: block;
}

.route-form input,
.route-form select {
  width: 100%;
  padding: 11px 13px;
  border-radius: 8px;
  border: 1px solid var(--cinza-borda);
  font-size: .92rem;
  font-family: var(--sans);
}

.modo-row {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.modo-btn {
  padding: 9px 14px;
  border-radius: 20px;
  border: 1.5px solid var(--cinza-borda);
  background: #fff;
  font-size: .82rem;
}

.modo-btn.ativo {
  background: var(--azul-profundo);
  color: #fff;
  border-color: var(--azul-profundo);
}

/* ---------- TRANSPORT ---------- */
.transport-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 16px;
}

.transport-card {
  background: #fff;
  border: 1px solid var(--cinza-borda);
  border-radius: 12px;
  padding: 18px;
  text-align: center;
}

.transport-card .ic {
  font-size: 1.7rem;
  margin-bottom: 8px;
}

.transport-card h4 {
  font-size: .95rem;
  margin-bottom: 6px;
}

.transport-card p {
  font-size: .8rem;
  margin: 0;
}

@media(max-width:900px) {
  .transport-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* ---------- GUIDE ---------- */
.guide-tabs {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
  margin-bottom: 26px;
}

.guide-tab {
  padding: 9px 16px;
  border-radius: 20px;
  border: 1.5px solid var(--cinza-borda);
  background: #fff;
  font-size: .85rem;
  font-weight: 600;
}

.guide-tab.ativo {
  background: var(--dourado);
  border-color: var(--dourado);
  color: var(--azul-profundo);
}

.guide-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.guide-card {
  background: #fff;
  border: 1px solid var(--cinza-borda);
  border-radius: 12px;
  overflow: hidden;
}

.guide-card .ph {
  height: 120px;
  background: linear-gradient(135deg, var(--dourado-claro), var(--dourado));
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
}

.guide-card .bd {
  padding: 16px;
}

.guide-card h4 {
  font-size: .95rem;
  margin-bottom: 6px;
}

.guide-card p {
  font-size: .82rem;
  margin: 0;
}

@media(max-width:900px) {
  .guide-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

/* ---------- CHECKLIST ---------- */
.checklist {
  background: #fff;
  border: 1px solid var(--cinza-borda);
  border-radius: var(--raio);
  padding: 28px;
  max-width: 640px;
}

.check-item {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 11px 0;
  border-bottom: 1px solid var(--cinza-borda);
  cursor: pointer;
}

.check-item:last-child {
  border-bottom: none;
}

.check-item input {
  width: 19px;
  height: 19px;
  margin-top: 2px;
  accent-color: var(--vermelho);
}

.check-item span {
  font-size: .92rem;
}

.check-item.marcado span {
  color: var(--cinza-medio);
  text-decoration: line-through;
}

.check-progress {
  margin-top: 18px;
  height: 8px;
  border-radius: 4px;
  background: var(--off-white);
  overflow: hidden;
}

.check-progress-bar {
  height: 100%;
  background: linear-gradient(90deg, var(--dourado), var(--vermelho));
  transition: width .3s;
}

.check-progress-label {
  font-size: .78rem;
  color: var(--cinza-medio);
  margin-top: 8px;
}

/* ---------- FOOTER ---------- */
footer.site {
  background: var(--azul-profundo);
  color: #c9d6e8;
  padding: 56px 0 24px;
}

.footer-grid {
  display: grid;
  grid-template-columns: 1.4fr 1fr 1fr 1fr;
  gap: 36px;
}

.footer-brand {
  display: flex;
  gap: 12px;
  align-items: flex-start;
}

.footer-brand strong {
  color: #fff;
  font-family: var(--serif);
  font-size: 1.05rem;
  display: block;
}

footer.site h5 {
  color: #fff;
  font-size: .82rem;
  letter-spacing: .06em;
  text-transform: uppercase;
  margin-bottom: 14px;
  font-family: var(--mono);
}

footer.site ul {
  list-style: none;
  padding: 0;
  margin: 0;
  display: grid;
  gap: 9px;
}

footer.site a {
  color: #c9d6e8;
  text-decoration: none;
  font-size: .87rem;
}

footer.site a:hover {
  color: var(--dourado-claro);
}

.footer-bottom {
  border-top: 1px solid rgba(255, 255, 255, .14);
  margin-top: 40px;
  padding-top: 20px;
  font-size: .78rem;
  display: flex;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
  color: #93a5c0;
}

.footer-disclaimer {
  background: rgba(255, 255, 255, .06);
  border-left: 3px solid var(--dourado);
  padding: 12px 16px;
  border-radius: 0 8px 8px 0;
  font-size: .82rem;
  margin-top: 24px;
  color: #dce6f4;
}

@media(max-width:900px) {
  .footer-grid {
    grid-template-columns: 1fr 1fr;
  }
}

/* ---------- FAB HELP ---------- */
.fab-ajuda {
  position: fixed;
  bottom: 22px;
  right: 22px;
  z-index: 600;
  background: var(--vermelho);
  color: #fff;
  border: none;
  padding: 16px 22px;
  border-radius: 50px;
  font-weight: 800;
  font-size: .9rem;
  box-shadow: 0 10px 30px rgba(194, 23, 43, .5);
  display: flex;
  align-items: center;
  gap: 9px;
  animation: pulse 2.4s infinite;
}

.fab-ajuda:hover {
  background: var(--vermelho-escuro);
}

@keyframes pulse {

  0%,
  100% {
    box-shadow: 0 10px 30px rgba(194, 23, 43, .5);
  }

  50% {
    box-shadow: 0 10px 30px rgba(194, 23, 43, .85), 0 0 0 8px rgba(194, 23, 43, .12);
  }
}

@media(max-width:600px) {
  .fab-ajuda span.txt {
    display: none;
  }

  .fab-ajuda {
    padding: 16px;
    border-radius: 50%;
  }
}

/* ---------- MODAL ---------- */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(10, 20, 35, .62);
  z-index: 900;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.modal-box {
  background: #fff;
  border-radius: 18px;
  max-width: 560px;
  width: 100%;
  max-height: 88vh;
  overflow-y: auto;
  padding: 30px;
  position: relative;
}

.modal-close {
  position: absolute;
  top: 16px;
  right: 16px;
  background: var(--off-white);
  border: none;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  font-size: 1.1rem;
}

.help-options {
  display: grid;
  gap: 10px;
  margin-top: 20px;
}

.help-opt {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 14px 16px;
  border: 1.5px solid var(--cinza-borda);
  border-radius: 12px;
  background: #fff;
  text-align: left;
  font-size: .92rem;
  font-weight: 600;
}

.help-opt:hover {
  border-color: var(--vermelho);
  background: #fff6f6;
}

.help-opt .ic {
  font-size: 1.3rem;
}

.help-detail {
  background: var(--off-white);
  border-radius: 12px;
  padding: 18px;
  margin-top: 16px;
}

.help-detail a.btn-sm {
  margin-top: 10px;
}

/* misc */
.grid-2 {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  align-items: center;
}

@media(max-width:900px) {
  .grid-2 {
    grid-template-columns: 1fr;
  }
}

.legend-note {
  font-size: .78rem;
  color: var(--cinza-medio);
  margin-top: 10px;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
}

/* =========================================================
   RESPONSIVIDADE MOBILE — BPTUR
   ========================================================= */

/* Evita problemas de largura em qualquer dispositivo */
html,
body,
#app {
  margin: 0;
  padding: 0;
  width: 100%;
  min-height: 100%;
}

* {
  box-sizing: border-box;
}

body {
  -webkit-text-size-adjust: 100%;
}

/* Evita que textos grandes estourem os cards */
h1,
h2,
h3,
h4,
p,
span,
b,
small,
a {
  overflow-wrap: anywhere;
}

/* Melhor área de toque para celular */
button,
a,
input,
select {
  -webkit-tap-highlight-color: transparent;
}

/* =========================================================
   TABLETS
   ========================================================= */

@media (max-width: 980px) {

  .container {
    width: 100%;
    max-width: none;
    margin: 0;
    padding-left: 20px;
    padding-right: 20px;
  }

  section {
    padding: 64px 0;
  }

  /* HEADER */
  .header-row {
    min-height: 64px;
    padding: 10px 20px;
    gap: 10px;
  }

  .brand {
    min-width: 0;
    flex: 1;
  }

  .brand-text {
    min-width: 0;
  }

  .brand-text strong {
    font-size: .95rem;
  }

  .brand-text span {
    font-size: .56rem;
  }

  .header-actions {
    flex-shrink: 0;
  }

  .btn-emergencia {
    padding: 9px 12px;
    font-size: .78rem;
  }

  .lang-btn {
    padding: 8px;
  }

  /* HERO */
  .hero {
    padding: 72px 0 48px;
  }

  .hero-grid {
    grid-template-columns: 1fr;
    gap: 36px;
  }

  .hero-brasao-wrap {
    order: -1;
  }

  .hero-brasao-card {
    padding: 28px;
  }

  .quick-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  /* EXPLORE */
  .explore-layout {
    grid-template-columns: 1fr;
  }

  .poi-list {
    max-height: 300px;
  }

  #map {
    height: 420px;
  }

  /* EMERGENCY */
  .emg-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  /* INSTITUTIONAL */
  .inst-layout {
    grid-template-columns: 1fr;
  }

  /* TRANSPORT */
  .transport-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  /* GUIDE */
  .guide-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  /* FOOTER */
  .footer-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}


/* =========================================================
   SMARTPHONES — 768px
   ========================================================= */

@media (max-width: 768px) {

  /* BASE */
  :root {
    --raio: 12px;
  }

  .container {
    padding-left: 16px;
    padding-right: 16px;
  }

  section {
    padding: 52px 0;
  }

  .section-head {
    margin-bottom: 30px;
  }

  .section-head h2 {
    font-size: clamp(1.75rem, 7vw, 2.2rem);
  }

  .section-head p {
    font-size: .92rem;
  }


  /* =====================================================
     BARRA DE ACESSIBILIDADE
     ===================================================== */

  .a11y-bar .container {
    justify-content: center;
    gap: 6px;
    padding: 7px 12px;
  }

  .a11y-bar .container>span {
    width: 100%;
    text-align: center;
    margin-right: 0 !important;
    font-size: .65rem;
  }

  .a11y-bar button {
    padding: 5px 8px;
    font-size: .7rem;
  }


  /* =====================================================
     HEADER
     ===================================================== */

  header.site {
    border-bottom-width: 2px;
  }

  .header-row {
    padding: 9px 16px;
    gap: 8px;
  }

  .brand {
    gap: 8px;
  }

  .brand .brasao {
    width: 32px !important;
    height: 38px !important;
  }

  .brand-text strong {
    font-size: .88rem;
  }

  .brand-text span {
    font-size: .5rem;
    letter-spacing: .08em;
  }

  .header-actions {
    gap: 6px;
  }

  /* Esconde botão emergência para liberar espaço */
  .btn-emergencia {
    padding: 8px 9px;
    font-size: 0;
    gap: 0;
  }

  .btn-emergencia::first-letter {
    font-size: 1rem;
  }

  .lang-btn {
    font-size: 0;
    padding: 8px;
  }

  .lang-btn:first-letter {
    font-size: 1rem;
  }

  .burger {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 40px;
    height: 40px;
    padding: 0;
    font-size: 1.2rem;
  }

  nav.main {
    margin-left: -16px !important;
    margin-right: -16px !important;
    width: calc(100% + 32px) !important;
    margin-top: 8px !important;
    margin-bottom: -9px !important;
    padding: 6px 12px 12px !important;
  }

  nav.main a {
    min-height: 46px;
    display: flex;
    align-items: center;
    padding: 12px 10px;
    font-size: .9rem;
  }


  /* =====================================================
     HERO
     ===================================================== */

  .hero {
    padding: 52px 0 38px;
  }

  .hero-grid {
    gap: 28px;
  }

  .hero-brasao-card {
    width: 100%;
    max-width: 240px;
    padding: 22px;
    border-radius: 20px;
  }

  .hero-brasao-card .brasao {
    width: 90px !important;
    height: 105px !important;
  }

  .hero-brasao-card small {
    font-size: .65rem;
  }

  .hero-eyebrow {
    font-size: .62rem;
    letter-spacing: .1em;
    margin-bottom: 12px;
  }

  .hero h1 {
    font-size: clamp(2.25rem, 13vw, 3.2rem);
    line-height: 1;
    margin-bottom: 16px;
  }

  .hero p.lead {
    font-size: 1rem;
    line-height: 1.55;
    margin-bottom: 24px;
  }

  .hero-ctas {
    flex-direction: column;
    width: 100%;
  }

  .hero-ctas .btn {
    width: 100%;
    justify-content: center;
    min-height: 50px;
  }


  /* =====================================================
     QUICK ACCESS
     ===================================================== */

  .quick-access {
    margin-top: 38px;
  }

  .quick-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 9px;
  }

  .qa-card {
    min-height: 92px;
    padding: 14px 10px;
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .qa-card .ic {
    font-size: 1.35rem;
    margin-bottom: 5px;
  }

  .qa-card b {
    font-size: .72rem;
    line-height: 1.3;
  }


  /* =====================================================
     SEARCH
     ===================================================== */

  .search-wrap {
    padding: 28px 0 !important;
  }

  .search-title {
    font-size: 1.05rem;
    line-height: 1.3;
  }

  .search-box {
    flex-direction: column;
    padding: 7px;
    gap: 7px;
  }

  .search-box input {
    width: 100%;
    min-height: 46px;
    font-size: 16px;
  }

  .search-box button {
    width: 100%;
    min-height: 46px;
    padding: 10px;
  }


  /* =====================================================
     WANNA GO
     ===================================================== */

  .wanna-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 9px;
  }

  .wanna-btn {
    min-height: 105px;
    padding: 14px 8px;
    font-size: .78rem;
    line-height: 1.3;
  }

  .wanna-btn .ic {
    font-size: 1.5rem;
    margin-bottom: 7px;
  }

  .wanna-result {
    padding: 17px;
    margin-top: 18px;
  }


  /* =====================================================
     MAPA
     ===================================================== */

  .explore-layout {
    display: flex;
    flex-direction: column;
    gap: 16px;
  }

  .poi-list {
    width: 100%;
    max-height: 280px;
  }

  .poi-filter {
    padding: 10px;
    position: sticky;
    top: 0;
    z-index: 2;
    background: #fff;
  }

  .poi-filter input {
    min-height: 44px;
    font-size: 16px;
  }

  .poi-item {
    min-height: 62px;
    padding: 12px;
  }

  .poi-item b {
    font-size: .82rem;
  }

  .poi-item small {
    display: block;
    margin-top: 3px;
    line-height: 1.35;
  }

  #map {
    width: 100%;
    height: 350px;
    border-radius: 12px;
  }

  .card {
    padding: 18px;
  }

  .poi-card-detail {
    margin-top: 12px;
  }

  .poi-photo {
    height: 145px;
  }

  .poi-meta div {
    flex-direction: column;
    gap: 2px;
  }

  .poi-meta .k {
    min-width: 0;
  }

  .poi-actions {
    flex-direction: column;
  }

  .poi-actions .btn-sm {
    width: 100%;
    justify-content: center;
    min-height: 44px;
  }


  /* =====================================================
     TIMELINE
     ===================================================== */

  .timeline {
    margin-left: 6px;
  }

  .tl-item {
    padding-left: 22px;
    padding-bottom: 25px;
  }

  .tl-item h3 {
    font-size: 1rem;
  }

  .tl-body p {
    font-size: .88rem;
  }


  /* =====================================================
     SEGURANÇA
     ===================================================== */

  .safety-grid {
    grid-template-columns: 1fr;
    gap: 10px;
  }

  .safety-card {
    padding: 15px;
  }

  .safety-card p {
    font-size: .85rem;
  }

  .accordion {
    border-radius: 10px;
  }

  .acc-head {
    padding: 14px;
    font-size: .85rem;
  }


  /* =====================================================
     EMERGÊNCIA
     ===================================================== */

  .emg-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 9px;
  }

  .emg-card {
    min-height: 135px;
    padding: 15px 8px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
  }

  .emg-card .ic {
    font-size: 1.6rem;
  }

  .emg-card .num {
    font-size: 1.35rem;
  }

  .emg-card b {
    font-size: .7rem;
    line-height: 1.3;
  }

  .emg-note {
    padding: 13px;
    font-size: .78rem;
    align-items: flex-start;
  }

  .bptur-contact {
    padding: 18px;
  }

  .bptur-contact-grid {
    grid-template-columns: 1fr;
  }

  .info-row {
    flex-direction: column;
    gap: 3px;
    font-size: .82rem;
  }

  .info-row .k {
    min-width: 0;
  }


  /* =====================================================
     INSTITUCIONAL
     ===================================================== */

  .inst-layout {
    gap: 25px;
  }

  .inst-stats {
    grid-template-columns: 1fr;
    gap: 8px;
  }

  .inst-stat {
    padding: 13px;
  }

  .gallery {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 8px;
  }

  .gallery-item {
    aspect-ratio: 1 / 1;
  }

  .gallery-item span {
    font-size: .55rem;
  }


  /* =====================================================
     COMO CHEGAR
     ===================================================== */

  .route-form {
    padding: 18px;
    width: 100%;
  }

  .route-form input,
  .route-form select {
    min-height: 46px;
    font-size: 16px;
  }

  .modo-row {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 7px;
  }

  .modo-btn {
    min-height: 44px;
    padding: 8px 5px;
    font-size: .75rem;
  }

  .route-form .btn {
    width: 100%;
    min-height: 48px;
  }


  /* =====================================================
     TRANSPORTE
     ===================================================== */

  .transport-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 9px;
  }

  .transport-card {
    padding: 14px 9px;
  }

  .transport-card .ic {
    font-size: 1.5rem;
  }

  .transport-card h4 {
    font-size: .82rem;
  }

  .transport-card p {
    font-size: .72rem;
    line-height: 1.4;
  }


  /* =====================================================
     GUIA
     ===================================================== */

  .guide-tabs {
    display: flex;
    flex-wrap: nowrap;
    overflow-x: auto;
    padding-bottom: 8px;
    margin-right: -16px;
    padding-right: 16px;
    scrollbar-width: none;
  }

  .guide-tabs::-webkit-scrollbar {
    display: none;
  }

  .guide-tab {
    flex: 0 0 auto;
    min-height: 42px;
    padding: 8px 13px;
    font-size: .75rem;
  }

  .guide-grid {
    grid-template-columns: 1fr;
    gap: 10px;
  }

  .guide-card {
    display: flex;
  }

  .guide-card .ph {
    width: 90px;
    min-width: 90px;
    height: auto;
  }

  .guide-card .bd {
    padding: 13px;
  }

  .guide-card h4 {
    font-size: .85rem;
  }

  .guide-card p {
    font-size: .75rem;
  }


  /* =====================================================
     CHECKLIST
     ===================================================== */

  .checklist {
    padding: 18px;
    width: 100%;
  }

  .check-item {
    min-height: 48px;
    align-items: center;
  }

  .check-item span {
    font-size: .82rem;
  }


  /* =====================================================
     FOOTER
     ===================================================== */

  footer.site {
    padding: 42px 0 20px;
  }

  .footer-grid {
    grid-template-columns: 1fr;
    gap: 28px;
  }

  .footer-bottom {
    flex-direction: column;
    font-size: .68rem;
  }
}


/* =========================================================
   SMARTPHONES PEQUENOS — 480px
   ========================================================= */

@media (max-width: 480px) {

  .container {
    padding-left: 13px;
    padding-right: 13px;
  }

  section {
    padding: 44px 0;
  }

  /* HEADER */

  .header-row {
    padding-left: 13px;
    padding-right: 13px;
  }

  .brand-text strong {
    font-size: .78rem;
  }

  .brand-text span {
    font-size: .43rem;
  }

  .brand .brasao {
    width: 28px !important;
    height: 34px !important;
  }

  .header-actions {
    gap: 4px;
  }

  .burger {
    width: 38px;
    height: 38px;
  }


  /* HERO */

  .hero {
    padding-top: 42px;
  }

  .hero-brasao-card {
    max-width: 200px;
    padding: 18px;
  }

  .hero-brasao-card .brasao {
    width: 75px !important;
    height: 90px !important;
  }

  .hero h1 {
    font-size: 2.45rem;
  }

  .hero p.lead {
    font-size: .9rem;
  }

  .hero-eyebrow {
    font-size: .55rem;
  }


  /* QUICK ACCESS */

  .quick-grid {
    gap: 7px;
  }

  .qa-card {
    min-height: 84px;
    padding: 10px 6px;
  }

  .qa-card .ic {
    font-size: 1.2rem;
  }

  .qa-card b {
    font-size: .66rem;
  }


  /* WANNA */

  .wanna-btn {
    min-height: 94px;
    font-size: .7rem;
  }


  /* MAP */

  #map {
    height: 300px;
  }

  .poi-list {
    max-height: 250px;
  }


  /* EMERGENCY */

  .emg-grid {
    grid-template-columns: 1fr 1fr;
  }

  .emg-card {
    min-height: 125px;
    padding: 10px 5px;
  }

  .emg-card .num {
    font-size: 1.15rem;
  }

  .emg-card b {
    font-size: .62rem;
  }


  /* TRANSPORT */

  .transport-grid {
    grid-template-columns: 1fr 1fr;
  }


  /* GALLERY */

  .gallery {
    grid-template-columns: 1fr 1fr;
  }


  /* MODAL */

  .modal-overlay {
    padding: 10px;
  }

  .modal-box {
    max-height: 92vh;
    padding: 22px 16px;
    border-radius: 14px;
  }

  .modal-box h3 {
    font-size: 1.25rem;
    padding-right: 35px;
  }

  .help-opt {
    min-height: 50px;
    padding: 12px;
    font-size: .8rem;
  }


  /* FAB */

  .fab-ajuda {
    right: 14px;
    bottom: 14px;
    width: 54px;
    height: 54px;
    padding: 0;
    justify-content: center;
  }
}


/* =========================================================
   TELAS MUITO PEQUENAS — 360px
   ========================================================= */

@media (max-width: 360px) {

  .container {
    padding-left: 10px;
    padding-right: 10px;
  }

  .brand-text span {
    display: none;
  }

  .brand-text strong {
    font-size: .75rem;
  }

  .hero h1 {
    font-size: 2.15rem;
  }

  .quick-grid,
  .wanna-grid {
    grid-template-columns: 1fr 1fr;
  }

  .qa-card b {
    font-size: .62rem;
  }

  .wanna-btn {
    min-height: 90px;
  }

  .emg-card .ic {
    font-size: 1.4rem;
  }

  .emg-card .num {
    font-size: 1rem;
  }

  .emg-card b {
    font-size: .57rem;
  }

  .modo-row {
    grid-template-columns: 1fr;
  }

  .gallery {
    gap: 6px;
  }
}


/* =========================================================
   ACESSIBILIDADE / TOUCH
   ========================================================= */

@media (hover: none) and (pointer: coarse) {

  button,
  a {
    min-height: 44px;
  }

  .qa-card:hover,
  .btn:hover,
  .emg-card:hover {
    transform: none;
  }

  .qa-card:active,
  .wanna-btn:active,
  .emg-card:active,
  .guide-tab:active {
    transform: scale(.98);
  }
}


/* =========================================================
   SAFE AREA — CELULARES COM NOTCH
   ========================================================= */

@supports (padding: env(safe-area-inset-bottom)) {

  .fab-ajuda {
    bottom: calc(14px + env(safe-area-inset-bottom));
  }

  footer.site {
    padding-bottom: calc(20px + env(safe-area-inset-bottom));
  }
}
</style>
