# DAILY-NEWS-11-10-2025
<html lang="it">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Analisi Mercati Globali - 11 Nov 2025</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'bg-base': '#FBF9F4',
                        'text-main': '#2c3e50',
                        'text-accent': '#605A53',
                        'brand-primary': '#B08F68',
                        'brand-secondary': '#8A817C',
                        'card-bg': '#FFFFFF',
                        'border-color': '#E0DCD3',
                    },
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                }
            }
        }
    </script>
    <style>
        body {
            -webkit-font-smoothing: antialiased;
            -moz-osx-font-smoothing: grayscale;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 800px;
            margin-left: auto;
            margin-right: auto;
            height: 40vh;
            max-height: 450px;
        }
        @media (max-width: 768px) {
            .chart-container {
                height: 50vh;
                max-height: 400px;
            }
        }
        .nav-link {
            @apply px-3 py-2 text-sm font-medium text-text-accent transition-colors duration-200;
        }
        .nav-link:hover, .nav-link.active {
            @apply text-brand-primary;
        }
        .tab-button {
            @apply px-4 py-2 text-sm font-semibold rounded-md transition-all duration-200 border border-transparent;
        }
        .tab-button.active {
            @apply bg-brand-primary text-white;
        }
        .tab-button:not(.active) {
            @apply text-text-accent bg-card-bg hover:bg-gray-50 border-border-color;
        }
        .scenario-header {
            @apply flex justify-between items-center p-4 bg-gray-50 rounded-t-lg cursor-pointer transition-colors duration-200 hover:bg-gray-100;
        }
        .scenario-header.active {
            @apply bg-brand-secondary text-white;
        }
        .scenario-content {
            @apply p-4 border border-t-0 border-border-color rounded-b-lg;
        }
        .data-toggle-btn {
             @apply px-4 py-2 text-sm font-medium rounded-md transition-colors duration-200 border;
        }
        .data-toggle-btn.active {
            @apply bg-brand-primary text-white border-brand-primary;
        }
        .data-toggle-btn:not(.active) {
            @apply bg-white text-text-accent border-border-color hover:bg-gray-50;
        }
    </style>
</head>
<body class="bg-bg-base text-text-main font-sans leading-relaxed">

    <!-- Chosen Palette: Warm Neutral (Base: #FBF9F4, Text: #2c3e50, Accent: #B08F68, Secondary: #8A817C) -->
    <!-- Application Structure Plan: L'architettura è un dashboard tematico, non una replica lineare del report. Inizia con una sintesi di alto livello e indicatori chiave (Sintesi). Segue la sezione più interattiva, "Analisi Comparativa", che trasforma la tabella dati in un grafico a barre commutabile (Macro vs. Inflazione) per un confronto immediato. Successivamente, "Approfondimento Settoriale" utilizza un sistema di schede (tab) per suddividere l'analisi testuale (Tech, Industriali, Difensivi), migliorando la leggibilità. "Focus Rischio" raggruppa logicamente temi complessi (Tassi, Banche, Euro Digitale, Materie Prime) in schede informative. "Scenari Futuri" impiega un sistema a fisarmonica (accordion) per presentare i tre scenari in modo compatto. Infine, "Implicazioni" elenca i punti chiave per l'investitore. Questo flusso (Sintesi -> Dati Interattivi -> Dettagli Settoriali -> Analisi Rischi -> Proiezioni -> Azioni) è progettato per una navigazione intuitiva e una scoperta progressiva, rendendo i dati complessi più accessibili. -->
    <!-- Visualization & Content Choices: 1. Indicatori (Sintesi): Info: S&P, Nasdaq, 10y T-Bond. Goal: Informare (snapshot). Viz: Schede HTML/Tailwind. Interaction: Nessuna. Justification: Contesto immediato. 2. Confronto (Analisi Comparativa): Info: Dati tabella (Crescita, Disoccupazione, Inflazione). Goal: Comparare. Viz: Grafico a Barre Raggruppate (Chart.js Canvas). Interaction: Bottoni per alternare set di dati ('Macro' vs 'Inflazione'). Justification: Visualizzazione dati molto più efficace di una tabella, l'interazione gestisce la complessità. Library: Chart.js. 3. Settori (Approfondimento Settoriale): Info: Testo su Tech, Industriali, Difensivi. Goal: Organizzare. Viz: Schede (Tab) HTML/JS. Interaction: Click su bottoni per mostrare/nascondere contenuto. Justification: Suddivide un lungo blocco di testo. Library: Vanilla JS. 4. Scenari (Scenari Futuri): Info: Testo su scenari Base, Negativo, Positivo. Goal: Organizzare. Viz: Fisarmonica (Accordion) HTML/JS. Interaction: Click su titolo per espandere/collassare. Justification: UI compatta. Library: Vanilla JS. 5. Contenuto Testuale (Sintesi, Rischio, Implicazioni): Info: Paragrafi dal report. Goal: Informare/Contestualizzare. Viz: Blocchi di testo e liste stilizzate (HTML/Tailwind). Justification: Contenuto essenziale di supporto. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->

    <header classs="bg-card-bg shadow-sm sticky top-0 z-50 w-full">
        <nav class="container mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row justify-between items-center py-4">
            <h1 class="text-xl font-bold text-text-main">
                <span class="text-brand-primary">DAILY NEWS</span> / Analisi Mercati Globali
            </h1>
            <div class="flex flex-wrap justify-center gap-x-2 gap-y-1 mt-3 sm:mt-0">
                <a href="#sintesi" class="nav-link active">Sintesi</a>
                <a href="#dati" class="nav-link">Dati a Confronto</a>
                <a href="#settori" class="nav-link">Settori</a>
                <a href="#rischio" class="nav-link">Focus Rischio</a>
                <a href="#scenari" class="nav-link">Scenari</a>
                <a href="#implicazioni" class="nav-link">Implicazioni</a>
            </div>
        </nav>
    </header>

    <main class="container mx-auto p-4 sm:p-6 lg:p-8 space-y-16 mt-6">

        <section id="sintesi" class="scroll-mt-20">
            <h2 class="text-3xl font-bold text-text-main mb-4">Sintesi Globale: Sollievo e Cautela</h2>
            <p class="text-lg text-text-accent max-w-4xl mb-8">
                Il panorama finanziario è in una fase delicata. La speranza di una risoluzione per lo shutdown federale USA ha generato un forte sollievo nei mercati azionari, ma dietro questo impulso si celano dinamiche macroeconomiche e regolamentari complesse. Questo dashboard esplora i driver globali, lo stato dei settori chiave e le implicazioni per gli investitori in un contesto di equilibrio fluido tra opportunità e rischi.
            </p>
            <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
                <div class="bg-card-bg p-6 rounded-lg shadow-md border border-border-color">
                    <h3 class="text-sm font-semibold text-text-accent uppercase">S&P 500</h3>
                    <p class="text-3xl font-bold text-green-600 mt-2">+0,8%</p>
                    <p class="text-sm text-text-accent mt-1">Rialzo recente post-notizie shutdown.</p>
                </div>
                <div class="bg-card-bg p-6 rounded-lg shadow-md border border-border-color">
                    <h3 class="text-sm font-semibold text-text-accent uppercase">NASDAQ</h3>
                    <p class="text-3xl font-bold text-green-600 mt-2">+1,0%</p>
                    <p class="text-sm text-text-accent mt-1">Sollievo psicologico guida i titoli tech.</p>
                </div>
                <div class="bg-card-bg p-6 rounded-lg shadow-md border border-border-color">
                    <h3 class="text-sm font-semibold text-text-accent uppercase">TREASURY USA 10Y</h3>
                    <p class="text-3xl font-bold text-red-600 mt-2">+5 bps</p>
                    <p class="text-sm text-text-accent mt-1">Riallocazione da rifugi verso asset rischiosi.</p>
                </div>
            </div>
        </section>

        <section id="dati" class="scroll-mt-20">
            <h2 class="text-3xl font-bold text-text-main mb-4">Analisi Comparativa: USA vs Europa</h2>
            <p class="text-lg text-text-accent max-w-4xl mb-6">
                I dati macroeconomici evidenziano una netta divergenza tra la performance statunitense e quella europea. Utilizza i bottoni sottostanti per visualizzare il confronto tra i principali indicatori di crescita, occupazione e inflazione.
            </p>
            <div class="flex justify-center space-x-4 mb-6">
                <button id="toggleMacro" class="data-toggle-btn active">Crescita e Occupazione</button>
                <button id="toggleInflazione" class="data-toggle-btn">Inflazione Stimata</button>
            </div>
            <div class="bg-card-bg p-4 sm:p-6 rounded-lg shadow-md border border-border-color">
                <div class="chart-container">
                    <canvas id="comparisonChart"></canvas>
                </div>
            </div>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mt-8">
                <div class="bg-card-bg p-6 rounded-lg shadow-md border border-border-color">
                    <h3 class="text-xl font-bold text-text-main mb-3">Settori Chiave</h3>
                    <ul class="space-y-2">
                        <li><strong>USA:</strong> <span class="text-text-accent">Tech, Ciclici, Export</span></li>
                        <li><strong>Europa/Italia:</strong> <span class="text-text-accent">Industriali, Difensivi</span></li>
                    </ul>
                </div>
                <div class="bg-card-bg p-6 rounded-lg shadow-md border border-border-color">
                    <h3 class="text-xl font-bold text-text-main mb-3">Vulnerabilità Principali</h3>
                    <ul class="space-y-2">
                        <li><strong>USA:</strong> <span class="text-text-accent">Valutazioni tech elevate, ciclo tassi</span></li>
                        <li><strong>Europa/Italia:</strong> <span class="text-text-accent">Crescita lenta, regolamentazione bancaria</span></li>
                    </ul>
                </div>
            </div>
        </section>

        <section id="settori" class="scroll-mt-20">
            <h2 class="text-3xl font-bold text-text-main mb-4">Approfondimento Settoriale</h2>
            <p class="text-lg text-text-accent max-w-4xl mb-6">
                Non tutti i settori reagiscono allo stesso modo. L'analisi odierna evidenzia vulnerabilità nel tech, un cauto ottimismo negli industriali e un ruolo persistente per i difensivi. Seleziona un settore per approfondire.
            </p>
            <div class="flex flex-wrap gap-2 mb-4">
                <button class="tab-button active" data-tab="tech">Tecnologia</button>
                <button class="tab-button" data-tab="industriali">Industriali e Ciclici</button>
                <button class="tab-button" data-tab="difensivi">Settori Difensivi</button>
            </div>
            <div class="bg-card-bg rounded-lg shadow-md border border-border-color overflow-hidden">
                <div id="tech" class="tab-content p-6">
                    <h3 class="text-2xl font-bold text-text-main mb-3">Tecnologia: Valutazioni sotto esame</h3>
                    <p class="text-text-accent mb-4">
                        Il settore tech continua a generare interesse, ma appare più vulnerabile. La recente vendita della partecipazione in <strong>NVIDIA per $5,83 miliardi USD</strong> da parte di grandi investitori ha alimentato preoccupazioni sulla sostenibilità delle valutazioni elevate nel segmento IA.
                    </p>
                    <p class="text-text-accent">
                        La narrativa della crescita futura spinge molti titoli high-growth, ma senza fondamentali chiaramente rinforzati (utile netto, flussi di cassa) il rischio di revisione rimane elevato.
                    </p>
                </div>
                <div id="industriali" class="tab-content p-6 hidden">
                    <h3 class="text-2xl font-bold text-text-main mb-3">Industriali e Ciclici: Segnali di recupero</h3>
                    <p class="text-text-accent mb-4">
                        Questi settori stanno beneficiando del miglioramento del sentimento: ordini di macchinari, trasporti e infrastrutture presentano segnali di recupero.
                    </p>
                    <p class="text-text-accent">
                        Tuttavia, la domanda effettiva e la capacità produttiva a pieno regime restano da confermare. La sostenibilità del rimbalzo dipenderà dalla qualità della ripresa: se guidata da politiche pubbliche temporanee o da un effetto strutturale.
                    </p>
                </div>
                <div id="difensivi" class="tab-content p-6 hidden">
                    <h3 class="text-2xl font-bold text-text-main mb-3">Settori Difensivi: Un ruolo centrale</h3>
                    <p class="text-text-accent mb-4">
                        Anche in una fase di ripresa, i titoli difensivi conservano un ruolo centrale per la costruzione del portafoglio.
                    </p>
                    <p class="text-text-accent">
                        La volatilità residua e il rischio di shock simultanei (tassi + valutazioni) li rendono un ancoraggio utile. La strategia suggerita è di mantenerli come componente stabile, non solo come residuo.
                    </p>
                </div>
            </div>
        </section>

        <section id="rischio" class="scroll-mt-20">
            <h2 class="text-3xl font-bold text-text-main mb-4">Focus: Rischio, Tassi e Finanziamento</h2>
            <p class="text-lg text-text-accent max-w-4xl mb-6">
                Oltre ai settori, i rischi strutturali provengono dai tassi, dalle valute e dalle dipendenze finanziarie. L'aumento dei rendimenti obbligazionari e la dipendenza dal dollaro in Europa sono temi cruciali da monitorare.
            </p>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                <div class="bg-card-bg p-6 rounded-lg shadow-md border border-border-color">
                    <h3 class="text-xl font-bold text-text-main mb-3">Dinamiche Tassi e Valute</h3>
                    <p class="text-text-accent">
                        Il dollaro, pur restando valuta di riserva, mostra debolezza riflettendo la propensione al rischio. I tassi restano tesi: l'aumento dei rendimenti <strong>Treasury (10y a ~4,6-4,9%)</strong> contro un <strong>Bund stabile</strong> aumenta il costo del capitale e penalizza gli asset ad alta duration (es. azioni growth).
                    </p>
                </div>
                <div class="bg-card-bg p-6 rounded-lg shadow-md border border-border-color">
                    <h3 class="text-xl font-bold text-text-main mb-3">Banche Europee e Funding USD</h3>
                    <p class="text-text-accent">
                        Secondo l'EBA, è aumentata l'esposizione delle banche europee al finanziamento in dollari (USD). Questo innalza la vulnerabilità a improvvisi rialzi nei tassi americani o a una riduzione degli afflussi di USD.
                    </p>
                </div>
                <div class="bg-card-bg p-6 rounded-lg shadow-md border border-border-color">
                    <h3 class="text-xl font-bold text-text-main mb-3">Italia e l'Euro Digitale</h3>
                    <p class="text-text-accent">
                        Il settore bancario italiano sostiene il progetto dell'Euro Digitale della ECB, ma con una richiesta chiara: i costi d'investimento necessari devono essere diluiti nel tempo per non penalizzare i margini operativi.
                    </p>
                </div>
                <div class="bg-card-bg p-6 rounded-lg shadow-md border border-border-color">
                    <h3 class="text-xl font-bold text-text-main mb-3">Materie Prime e Obbligazioni</h3>
                    <p class="text-text-accent">
                        Oro e argento hanno visto oscillazioni. Il mercato sembra prepararsi a una ripresa che richiederà supporto monetario, ma che non sarà "facile". Le correlazioni tra tassi, duration e materie prime diventano centrali.
                    </p>
                </div>
            </div>
        </section>

        <section id="scenari" class="scroll-mt-20">
            <h2 class="text-3xl font-bold text-text-main mb-4">Scenari e Proiezioni Strategiche</h2>
            <p class="text-lg text-text-accent max-w-4xl mb-6">
                Il percorso futuro non è lineare. Abbiamo identificato tre scenari principali: uno base di ripresa moderata, uno negativo "risk-off" e uno positivo di rilancio. Clicca su ciascuno scenario per esplorare i dettagli.
            </p>
            <div class="space-y-4">
                <div class="scenario-item">
                    <h3 class="scenario-header active" data-scenario="base">
                        <span class="font-bold text-lg">Scenario Base: Rimbalzo Moderato</span>
                        <span class="toggle-icon text-2xl transform transition-transform duration-200">-</span>
                    </h3>
                    <p id="base" class="scenario-content">
                        Continuazione del rimbalzo moderato. Europa e Italia beneficiano indirettamente della ripresa globale, ma con tassi e valutazioni ancora sotto pressione. La crescita resta contenuta.
                    </p>
                </div>
                <div class="scenario-item">
                    <h3 class="scenario-header" data-scenario="negativo">
                        <span class="font-bold text-lg">Scenario Negativo: Fase "Risk-Off"</span>
                        <span class="toggle-icon text-2xl transform transition-transform duration-200">+</span>
                    </h3>
                    <p id="negativo" class="scenario-content hidden">
                        Fallimento della risoluzione dello shutdown USA o dati macro peggiori del previsto portano a una nuova fase “risk-off”. Impatto forte su tech, banche europee esposte al dollaro e nazioni con crescita stagnante.
                    </p>
                </div>
                <div class="scenario-item">
                    <h3 class="scenario-header" data-scenario="positivo">
                        <span class="font-bold text-lg">Scenario Positivo: Rilancio "Risk-On"</span>
                        <span class="toggle-icon text-2xl transform transition-transform duration-200">+</span>
                    </h3>
                    <p id="positivo" class="scenario-content hidden">
                        Dati USA e globali migliori del previsto, aumento spesa pubblica, riforme efficaci in Italia. Conseguente aumento degli asset risk-on: export, industriali, banche sane. Potenziale fase di rilancio.
                    </p>
                </div>
            </div>
        </section>

        <section id="implicazioni" class="scroll-mt-20">
            <h2 class="text-3xl font-bold text-text-main mb-4">Implicazioni per l'Investitore</h2>
            <p class="text-lg text-text-accent max-w-4xl mb-6">
                In questo contesto, la selezione e la gestione attiva del rischio sono fondamentali. Il sollievo del mercato non elimina le questioni strutturali. Ecco le implicazioni chiave per la strategia di portafoglio.
            </p>
            <ul class="space-y-4">
                <li class="flex items-start p-4 bg-card-bg rounded-lg shadow border border-border-color">
                    <span class="text-brand-primary font-bold text-2xl mr-4">1.</span>
                    <span class="text-text-accent">
                        <strong>Rivedi la durata e la sensibilità al tasso:</strong> Asset a lunga scadenza e titoli growth ad alta valutazione devono essere rivisti alla luce dei tassi in aumento.
                    </span>
                </li>
                <li class="flex items-start p-4 bg-card-bg rounded-lg shadow border border-border-color">
                    <span class="text-brand-primary font-bold text-2xl mr-4">2.</span>
                    <span class="text-text-accent">
                        <strong>Seleziona fondamentali solidi:</strong> Privilegiare settori con capacità di resistere a una normalizzazione dei tassi e con ridotta dipendenza da narrative puramente futuriste.
                    </span>
                </li>
                <li class="flex items-start p-4 bg-card-bg rounded-lg shadow border border-border-color">
                    <span class="text-brand-primary font-bold text-2xl mr-4">3.</span>
                    <span class="text-text-accent">
                        <strong>Valuta opportunità in Italia:</strong> Monitorare export, fintech e digitalizzazione bancaria, senza sottovalutare il contesto regolamentare e i margini delle istituzioni.
                    </span>
                </li>
                <li class="flex items-start p-4 bg-card-bg rounded-lg shadow border border-border-color">
                    <span class="text-brand-primary font-bold text-2xl mr-4">4.</span>
                    <span class="text-text-accent">
                        <strong>Mantieni liquidità:</strong> Essere pronti a cogliere eventuali cambi di rotta e rispondere prontamente ai "trigger" (tassi, valute, regolamentazioni).
                    </span>
                </li>
                <li class="flex items-start p-4 bg-card-bg rounded-lg shadow border border-border-color">
                    <span class="text-brand-primary font-bold text-2xl mr-4">5.</span>
                    <span class="text-text-accent">
                        <strong>Monitora i flussi USD:</strong> Per chi opera a livello globale, tenere sotto controllo la dipendenza dal dollaro e la capacità delle banche di finanziarsi in USD.
                    </span>
                </li>
            </ul>
        </section>

    </main>

    <footer class="text-center p-8 text-text-accent text-sm mt-12 border-t border-border-color">
        <p>&copy; 11 Novembre 2025 - DAILY NEWS - Report Finanziario Interattivo</p>
        <p class="mt-1">Questo report è generato a solo scopo informativo.</p>
    </footer>

    <script>
        document.addEventListener('DOMContentLoaded', () => {

            const reportData = {
                macro: {
                    labels: ['Area Euro', 'Italia', 'USA'],
                    datasets: [
                        {
                            label: 'Crescita Reale Stimata 2025 (%)',
                            data: [1.1, 0.7, 2.25],
                            backgroundColor: 'rgba(176, 143, 104, 0.7)',
                            borderColor: 'rgba(176, 143, 104, 1)',
                            borderWidth: 1
                        },
                        {
                            label: 'Tasso di Disoccupazione (%)',
                            data: [6.5, 7.0, 3.5],
                            backgroundColor: 'rgba(138, 129, 124, 0.7)',
                            borderColor: 'rgba(138, 129, 124, 1)',
                            borderWidth: 1
                        }
                    ]
                },
                inflazione: {
                    labels: ['Area Euro', 'USA'],
                    datasets: [
                        {
                            label: 'Inflazione Stimata (%)',
                            data: [2.15, 3.0],
                            backgroundColor: 'rgba(176, 143, 104, 0.7)',
                            borderColor: 'rgba(176, 143, 104, 1)',
                            borderWidth: 1
                        }
                    ]
                }
            };

            let comparisonChart;

            function initChart() {
                const ctx = document.getElementById('comparisonChart').getContext('2d');
                if (ctx) {
                    comparisonChart = new Chart(ctx, {
                        type: 'bar',
                        data: reportData.macro,
                        options: {
                            responsive: true,
                            maintainAspectRatio: false,
                            scales: {
                                y: {
                                    beginAtZero: true,
                                    ticks: {
                                        callback: function(value) {
                                            return value + '%';
                                        }
                                    }
                                }
                            },
                            plugins: {
                                legend: {
                                    position: 'top',
                                },
                                tooltip: {
                                    callbacks: {
                                        label: function(context) {
                                            let label = context.dataset.label || '';
                                            if (label) {
                                                label += ': ';
                                            }
                                            if (context.parsed.y !== null) {
                                                label += context.parsed.y + '%';
                                            }
                                            return label;
                                        }
                                    }
                                }
                            }
                        }
                    });
                }
            }

            function updateChart(dataKey) {
                const data = reportData[dataKey];
                if (comparisonChart && data) {
                    comparisonChart.data.labels = data.labels;
                    comparisonChart.data.datasets = data.datasets;
                    comparisonChart.update();
                }
            }

            function setupChartToggle() {
                const toggleMacro = document.getElementById('toggleMacro');
                const toggleInflazione = document.getElementById('toggleInflazione');

                toggleMacro.addEventListener('click', () => {
                    updateChart('macro');
                    toggleMacro.classList.add('active');
                    toggleInflazione.classList.remove('active');
                });

                toggleInflazione.addEventListener('click', () => {
                    updateChart('inflazione');
                    toggleInflazione.classList.add('active');
                    toggleMacro.classList.remove('active');
                });
            }

            function setupNavigation() {
                const navLinks = document.querySelectorAll('.nav-link');
                const sections = document.querySelectorAll('section[id]');

                navLinks.forEach(link => {
                    link.addEventListener('click', e => {
                        e.preventDefault();
                        const targetId = link.getAttribute('href').substring(1);
                        const targetElement = document.getElementById(targetId);
                        if (targetElement) {
                            targetElement.scrollIntoView({
                                behavior: 'smooth'
                            });
                        }
                    });
                });
                
                function onScroll() {
                    let current = '';
                    sections.forEach(section => {
                        const sectionTop = section.offsetTop;
                        if (pageYOffset >= sectionTop - 100) {
                            current = section.getAttribute('id');
                        }
                    });

                    navLinks.forEach(link => {
                        link.classList.remove('active');
                        if (link.getAttribute('href').substring(1) === current) {
                            link.classList.add('active');
                        }
                    });
                }
                
                window.addEventListener('scroll', onScroll);
                onScroll();
            }

            function setupTabs() {
                const tabButtons = document.querySelectorAll('.tab-button');
                const tabContents = document.querySelectorAll('.tab-content');

                tabButtons.forEach(button => {
                    button.addEventListener('click', () => {
                        tabButtons.forEach(btn => btn.classList.remove('active'));
                        button.classList.add('active');

                        const targetId = button.dataset.tab;

                        tabContents.forEach(content => {
                            if (content.id === targetId) {
                                content.classList.remove('hidden');
                            } else {
                                content.classList.add('hidden');
                            }
                        });
                    });
                });
            }

            function setupAccordions() {
                const scenarioHeaders = document.querySelectorAll('.scenario-header');

                scenarioHeaders.forEach(header => {
                    header.addEventListener('click', () => {
                        const content = header.nextElementSibling;
                        const icon = header.querySelector('.toggle-icon');
                        
                        const isActive = header.classList.contains('active');
                        
                        scenarioHeaders.forEach(h => {
                            h.classList.remove('active');
                            h.nextElementSibling.classList.add('hidden');
                            h.querySelector('.toggle-icon').textContent = '+';
                        });

                        if (!isActive) {
                            header.classList.add('active');
                            content.classList.remove('hidden');
                            icon.textContent = '-';
                        }
                    });
                });
            }

            initChart();
            setupChartToggle();
            setupNavigation();
            setupTabs();
            setupAccordions();
        });
    </script>
</body>
</html>
