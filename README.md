<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lasionectrin Total Synthesis & Stereochemical Revision Explorer</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 320px;
            max-height: 400px;
        }
        @media (min-width: 768px) {
            .chart-container {
                height: 360px;
            }
        }
        .custom-scrollbar::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        .custom-scrollbar::-webkit-scrollbar-track {
            background: #f1f5f9;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb {
            background: #cbd5e1;
            border-radius: 4px;
        }
        .custom-scrollbar::-webkit-scrollbar-thumb:hover {
            background: #94a3b8;
        }
    </style>
</head>
<body class="bg-slate-50 text-slate-800 font-sans antialiased selection:bg-amber-100 selection:text-amber-900 custom-scrollbar">

    <!-- Chosen Palette: Warm Neutral Alchemy (Slate, Amber, Emerald, Sand) -->
    <!-- Application Structure Plan: The SPA is organized into five thematic interactive modules: 1. Biological Context & Stereochemical Revision (focusing on antimalarial activity and the [α]D optical rotation flip dataset), 2. Julia-Kocienski Optimization Explorer (interactive metric analysis of olefination parameters and additives), 3. Mechanistic Failure Laboratory (comparative interactive models explaining why Routes A & B failed due to low oxidation potentials and kinetic shunt pathways), 4. Successful Synthesis Endgame (a step-by-step walkthrough of Ligand-controlled Upjohn dihydroxylation and Mo(CO)6 lactonization), and 5. Complete Synthetic Data Matrix (searchable/filterable tabular repository of all steps and intermediates). This non-linear, interactive structure allows users to jump directly between mechanistic analysis, stereochemical comparisons, and reaction conditions, transforming a dense synthesis paper into an intuitive exploration tool. -->
    <!-- Visualization & Content Choices: 1. Stereoisomer Rotation Comparison -> Goal: Compare -> Chart.js Horizontal Bar Chart & Interactive Stereoisomer Switcher -> Allows side-by-side comparison of [α]D, chemical shifts, and NOESY status across all 4 stereoisomers. 2. Julia-Kocienski Optimization -> Goal: Compare -> Chart.js Dual-Axis Bar Chart + Interactive Filter Table -> Interactively demonstrates how LiCl additive dramatically increases E:Z ratio to 98:2 and yield to 98%. 3. Upjohn Ligand Selectivity -> Goal: Organize/Inform -> Dynamic Chart.js Donut Chart + Visual Diastereomer Switcher -> Interactively demonstrates how (DHQ)2PHAL vs (DHQD)2PHAL shifts dr from 4:1 to 1:4. 4. Complete Synthesis Matrix -> Goal: Organize -> Searchable HTML/JS Table -> Enables instant lookup of intermediates, reagents, yields, and HRMS data. Confirming NO SVG or Mermaid JS used; canvas and styled HTML components are used exclusively. -->
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->

    <!-- Navigation Bar -->
    <header class="sticky top-0 z-50 bg-slate-900/95 backdrop-blur border-b border-slate-800 text-white shadow-md">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <div class="flex items-center space-x-3">
                    <span class="text-amber-400 font-bold text-xl tracking-wide">🔬 Lasionectrin<span class="text-slate-400 text-xs ml-2 font-normal hidden sm:inline">Total Synthesis & Structural Revision</span></span>
                </div>
                <nav class="hidden md:flex space-x-1 text-sm font-medium">
                    <a href="#overview" class="px-3 py-2 rounded-md hover:bg-slate-800 hover:text-amber-400 transition-colors">Overview & Revision</a>
                    <a href="#olefination" class="px-3 py-2 rounded-md hover:bg-slate-800 hover:text-amber-400 transition-colors">Julia-Kocienski</a>
                    <a href="#failures" class="px-3 py-2 rounded-md hover:bg-slate-800 hover:text-amber-400 transition-colors">Mechanistic Failures</a>
                    <a href="#endgame" class="px-3 py-2 rounded-md hover:bg-slate-800 hover:text-amber-400 transition-colors">Route C Endgame</a>
                    <a href="#matrix" class="px-3 py-2 rounded-md hover:bg-slate-800 hover:text-amber-400 transition-colors">Data Matrix</a>
                </nav>
                <div class="md:hidden flex items-center">
                    <button id="mobile-menu-btn" class="p-2 rounded-md text-slate-300 hover:text-white hover:bg-slate-800 focus:outline-none">
                        ☰
                    </button>
                </div>
            </div>
        </div>
        <!-- Mobile menu -->
        <div id="mobile-menu" class="hidden md:hidden bg-slate-900 border-b border-slate-800 px-4 pt-2 pb-4 space-y-1 text-sm">
            <a href="#overview" class="block px-3 py-2 rounded-md hover:bg-slate-800 text-amber-400">Overview & Revision</a>
            <a href="#olefination" class="block px-3 py-2 rounded-md hover:bg-slate-800">Julia-Kocienski</a>
            <a href="#failures" class="block px-3 py-2 rounded-md hover:bg-slate-800">Mechanistic Failures</a>
            <a href="#endgame" class="block px-3 py-2 rounded-md hover:bg-slate-800">Route C Endgame</a>
            <a href="#matrix" class="block px-3 py-2 rounded-md hover:bg-slate-800">Data Matrix</a>
        </div>
    </header>

    <!-- Hero / Title Header -->
    <section class="bg-gradient-to-b from-slate-900 via-slate-800 to-slate-900 text-white py-12 px-4 sm:px-6 lg:px-8 border-b border-slate-800">
        <div class="max-w-7xl mx-auto text-center">
            <span class="inline-flex items-center px-3 py-1 rounded-full text-xs font-semibold bg-amber-500/10 text-amber-400 border border-amber-500/20 mb-4">
                Antimalarial Naphthopyrone Synthesis Dashboard
            </span>
            <h1 class="text-3xl sm:text-5xl font-extrabold tracking-tight mb-4">
                Total Synthesis, Stereochemical Revision & Mechanistic Analysis
            </h1>
            <p class="max-w-3xl mx-auto text-slate-300 text-base sm:text-lg leading-relaxed">
                An interactive exploration of the total synthesis of <span class="text-amber-300 font-semibold">Lasionectrin</span> (C₁₉H₂₀O₆), showcasing how ligand-controlled dihydroxylation, lithium-halide-promoted olefination, and molybdenum-mediated lactonization resolved the absolute configuration to <span class="text-emerald-400 font-semibold">(3S, 4S, 12S)-(-)-1</span>.
            </p>

            <!-- Metric Badges -->
            <div class="mt-8 grid grid-cols-2 md:grid-cols-4 gap-4 max-w-4xl mx-auto text-left">
                <div class="bg-slate-800/80 p-4 rounded-xl border border-slate-700/60 shadow-sm">
                    <div class="text-xs font-medium text-slate-400">Bioactivity (Pf3D7)</div>
                    <div class="text-2xl font-bold text-amber-400 mt-1">8.72 nM</div>
                    <div class="text-xs text-slate-400 mt-1">Chloroquine baseline PfLDH</div>
                </div>
                <div class="bg-slate-800/80 p-4 rounded-xl border border-slate-700/60 shadow-sm">
                    <div class="text-xs font-medium text-slate-400">Absolute Config Revision</div>
                    <div class="text-2xl font-bold text-emerald-400 mt-1">(3S, 4S, 12S)</div>
                    <div class="text-xs text-slate-400 mt-1">Revised from (3R, 4R, 12R)</div>
                </div>
                <div class="bg-slate-800/80 p-4 rounded-xl border border-slate-700/60 shadow-sm">
                    <div class="text-xs font-medium text-slate-400">Coupling Selectivity</div>
                    <div class="text-2xl font-bold text-blue-400 mt-1">98:2 E:Z</div>
                    <div class="text-xs text-slate-400 mt-1">Via KHMDS / LiCl inverse add.</div>
                </div>
                <div class="bg-slate-800/80 p-4 rounded-xl border border-slate-700/60 shadow-sm">
                    <div class="text-xs font-medium text-slate-400">Key Endgame Strategy</div>
                    <div class="text-2xl font-bold text-indigo-400 mt-1">Mo(CO)₆ + LiCl</div>
                    <div class="text-xs text-slate-400 mt-1">Lactonization & peri-demethylation</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Main Content Layout -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10 space-y-16">

        <!-- SECTION 1: Overview, Biological Context & Stereochemical Revision -->
        <section id="overview" class="scroll-mt-20">
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-6 sm:p-8">
                <div class="max-w-3xl mb-8">
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight flex items-center gap-2">
                        <span>🧪</span> 1. Biological Context & Stereochemical Revision
                    </h2>
                    <p class="mt-3 text-slate-600 text-sm sm:text-base leading-relaxed">
                        Lasionectrin is a secondary metabolite isolated from <em>Lasionectria</em> sp. (F-176,994) in Equatorial Guinea. Bioassay-guided fractionation using a high-throughput <em>Plasmodium falciparum</em> lactate dehydrogenase (PfLDH) screening platform identified lasionectrin as a potent antimalarial agent against chloroquine-sensitive <em>P. falciparum</em> (Pf3D7).
                    </p>
                    <p class="mt-2 text-slate-600 text-sm sm:text-base leading-relaxed">
                        Although initial studies assigned the all-<em>R</em> <span class="font-semibold text-slate-800">(3R,4R,12R)</span> configuration by biosynthetic analogy to monocerin, the total synthesis by Poral, Furkert, and Brimble established that natural lasionectrin is in fact the enantiomeric <span class="font-semibold text-emerald-700">(3S,4S,12S)-(-)-1</span> antipode. Crucially, chiroptical analyses revealed that the C12 stereocenter dictates the sign of specific optical rotation ([α]<sub>D</sub>).
                    </p>
                </div>

                <!-- Grid: Chiroptical Data Chart + Interactive Stereoisomer Inspector -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                    
                    <!-- Visual Chart Container -->
                    <div class="lg:col-span-6 bg-slate-50 p-5 rounded-xl border border-slate-200">
                        <div class="flex items-center justify-between mb-4">
                            <h3 class="text-base font-bold text-slate-800">Chiroptical Sign ([α]<sub>D</sub>) Across All 4 Stereoisomers</h3>
                            <span class="text-xs bg-slate-200 text-slate-700 px-2 py-1 rounded font-mono">c ~ 0.13 - 0.17 in MeOH/CHCl₃</span>
                        </div>
                        <div class="chart-container">
                            <canvas id="stereoisomerChart"></canvas>
                        </div>
                        <p class="text-xs text-slate-500 mt-3 text-center">
                            Note how changing C12 configuration flips the sign of optical rotation: all (12S) isomers are levorotatory (-), while all (12R) isomers are dextrorotatory (+).
                        </p>
                    </div>

                    <!-- Interactive Stereoisomer Card Switcher -->
                    <div class="lg:col-span-6 bg-amber-50/50 p-5 rounded-xl border border-amber-200/70">
                        <h3 class="text-base font-bold text-slate-800 mb-2">Interactive Stereoisomer Inspector</h3>
                        <p class="text-xs text-slate-600 mb-4">Click a stereoisomer to inspect its absolute/relative configuration, specific rotation, and distinct NMR spectroscopic fingerprints.</p>
                        
                        <div class="grid grid-cols-2 gap-2 mb-4">
                            <button onclick="updateStereoInspector('nat')" id="btn-stereo-nat" class="stereo-btn px-3 py-2 text-xs font-semibold rounded-lg border text-left transition-all bg-emerald-600 text-white border-emerald-600 shadow-sm">
                                🌿 Natural / Synthetic (-)-1<br><span class="text-[10px] opacity-90">(3S, 4S, 12S) - trans</span>
                            </button>
                            <button onclick="updateStereoInspector('plus1')" id="btn-stereo-plus1" class="stereo-btn px-3 py-2 text-xs font-semibold rounded-lg border text-left transition-all bg-white text-slate-700 border-slate-300 hover:border-amber-400">
                                🧪 Synthetic (+)-1<br><span class="text-[10px] text-slate-500">(3R, 4R, 12R) - trans</span>
                            </button>
                            <button onclick="updateStereoInspector('minusEpi')" id="btn-stereo-minusEpi" class="stereo-btn px-3 py-2 text-xs font-semibold rounded-lg border text-left transition-all bg-white text-slate-700 border-slate-300 hover:border-amber-400">
                                🔬 Synthetic (-)-12-epi-1<br><span class="text-[10px] text-slate-500">(3R, 4R, 12S) - cis</span>
                            </button>
                            <button onclick="updateStereoInspector('plusEpi')" id="btn-stereo-plusEpi" class="stereo-btn px-3 py-2 text-xs font-semibold rounded-lg border text-left transition-all bg-white text-slate-700 border-slate-300 hover:border-amber-400">
                                ⚙️ Synthetic (+)-12-epi-1<br><span class="text-[10px] text-slate-500">(3S, 4S, 12R) - cis</span>
                            </button>
                        </div>

                        <!-- Dynamic Display Box -->
                        <div id="stereo-details-box" class="bg-white p-4 rounded-lg border border-slate-200 text-xs space-y-3 shadow-inner">
                            <!-- Populated via JS -->
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- SECTION 2: Fragment Union & Julia-Kocienski Optimization -->
        <section id="olefination" class="scroll-mt-20">
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-6 sm:p-8">
                <div class="max-w-3xl mb-8">
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight flex items-center gap-2">
                        <span>⚙️</span> 2. Convergent Assembly & Julia-Kocienski Optimization
                    </h2>
                    <p class="mt-3 text-slate-600 text-sm sm:text-base leading-relaxed">
                        Fragment union between the sterically encumbered naphthaldehyde (<strong>11a/11b</strong>) and enantiopure PT-sulfone (<strong>5</strong>) proved highly sensitive to counterion identity, solvent polarity, and addition order. Standard conditions (KHMDS in DME) failed completely (0% yield) due to reversible aldol addition and carbanion self-condensation prior to the spirocyclic Smiles rearrangement.
                    </p>
                    <p class="mt-2 text-slate-600 text-sm sm:text-base leading-relaxed">
                        Introducing lithium halide additives (<strong>LiCl</strong> or <strong>LiBr</strong>) completely transformed the reaction profile. The lithium cation chelates the intermediate β-alkoxysulfone alkoxide and tetrazole nitrogen, stabilizing the <em>anti</em>-periplanar adduct required for high <em>E</em>-selectivity and elevated yields up to <strong>98%</strong>.
                    </p>
                </div>

                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
                    
                    <!-- Julia-Kocienski Chart -->
                    <div class="lg:col-span-6 bg-slate-50 p-5 rounded-xl border border-slate-200">
                        <div class="flex items-center justify-between mb-2">
                            <h3 class="text-base font-bold text-slate-800">Olefin Yield & E:Z Selectivity vs Reaction Conditions</h3>
                        </div>
                        <div class="chart-container">
                            <canvas id="olefinationChart"></canvas>
                        </div>
                        <p class="text-xs text-slate-500 mt-2 text-center">
                            Comparison of isolated yields (%) across various base, solvent, and halide additive combinations.
                        </p>
                    </div>

                    <!-- Filterable Optimization Table -->
                    <div class="lg:col-span-6 space-y-4">
                        <div class="flex items-center justify-between">
                            <h3 class="text-base font-bold text-slate-800">Olefination Screening Table</h3>
                            <select id="olefination-filter" onchange="filterOlefinationTable()" class="text-xs border border-slate-300 rounded-lg px-2 py-1 bg-white font-medium focus:ring-2 focus:ring-amber-500">
                                <option value="all">All Conditions (Entries 1-8)</option>
                                <option value="11a">TBS Naphthaldehyde 11a</option>
                                <option value="11b">Ac Naphthaldehyde 11b</option>
                                <option value="halide">Lithium Halide Additives Only</option>
                            </select>
                        </div>

                        <div class="overflow-x-auto border border-slate-200 rounded-xl bg-white shadow-sm">
                            <table class="w-full text-left text-xs">
                                <thead class="bg-slate-100 text-slate-700 uppercase font-semibold text-[10px] tracking-wider border-b border-slate-200">
                                    <tr>
                                        <th class="px-3 py-2.5">Substrate</th>
                                        <th class="px-3 py-2.5">Base & Solvent</th>
                                        <th class="px-3 py-2.5">Additive</th>
                                        <th class="px-3 py-2.5">Yield (%)</th>
                                        <th class="px-3 py-2.5">E:Z Ratio</th>
                                    </tr>
                                </thead>
                                <tbody id="olefination-tbody" class="divide-y divide-slate-100 font-mono text-[11px]">
                                    <!-- Populated dynamically via JS -->
                                </tbody>
                            </table>
                        </div>

                        <div class="bg-blue-50/80 border border-blue-200 rounded-lg p-3 text-xs text-blue-900 leading-relaxed">
                            <span class="font-bold">Inverse Addition Breakthrough:</span> For acetate substrate <strong>11b</strong>, pre-metalating sulfone <strong>5</strong> at -78 °C followed by cannula transfer into aldehyde <strong>11b</strong> + dry LiCl at -20 °C prevented competitive base-induced acetate cleavage, yielding <strong>98%</strong> olefin (E:Z = 98:2).
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- SECTION 3: Mechanistic Failures Laboratory -->
        <section id="failures" class="scroll-mt-20">
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-6 sm:p-8">
                <div class="max-w-3xl mb-8">
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight flex items-center gap-2">
                        <span>💥</span> 3. Mechanistic Failures & Key Shunt Pathways
                    </h2>
                    <p class="mt-3 text-slate-600 text-sm sm:text-base leading-relaxed">
                        Early synthetic strategies designed by analogy to monocerin encountered severe electronic and kinetic barriers. Exploring these failed pathways provided crucial insights into the chemical divergence between benzopyrones and naphthopyrones.
                    </p>
                </div>

                <!-- Interactive Comparison Deck for Failures -->
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
                    
                    <!-- Failure Mode 1 -->
                    <div class="border border-red-200 bg-red-50/30 rounded-xl p-5 relative overflow-hidden flex flex-col justify-between">
                        <div class="absolute top-0 right-0 bg-red-500 text-white text-[10px] font-bold px-3 py-1 rounded-bl-lg uppercase tracking-wider">
                            Electronic Failure (Route A)
                        </div>
                        <div>
                            <h3 class="text-lg font-bold text-slate-900 mb-2">PIDA/PIFA Hypervalent Iodine Cyclization</h3>
                            <div class="bg-white/80 p-3 rounded-lg border border-red-200 mb-4 font-mono text-xs text-slate-700">
                                Substrate 19 + PIDA or PIFA → 0% Product (Complete Intractable Decomposition)
                            </div>
                            <p class="text-xs text-slate-600 leading-relaxed mb-3">
                                <strong>Why Monocerin Succeeded:</strong> In monocerin's benzenoid precursor, high oxidation potential allows hypervalent iodine to selectively activate the exocyclic alkene as an iodonium intermediate.
                            </p>
                            <p class="text-xs text-slate-600 leading-relaxed">
                                <strong>Why Lasionectrin Failed:</strong> The 1,3-dimethoxynaphthalene core of ester <strong>19</strong> has a much lower oxidation potential than benzene. PIDA/PIFA preferentially oxidizes the naphthalene core via single-electron transfer (SET) prior to olefin activation, triggering rapid aromatic destruction.
                            </p>
                        </div>
                        <div class="mt-4 pt-3 border-t border-red-200/60 flex items-center justify-between text-xs font-semibold text-red-800">
                            <span>Target: Fused Naphthopyrone Lactone 20</span>
                            <span class="text-red-600 font-bold">Outcome: Decomposition</span>
                        </div>
                    </div>

                    <!-- Failure Mode 2 -->
                    <div class="border border-amber-200 bg-amber-50/30 rounded-xl p-5 relative overflow-hidden flex flex-col justify-between">
                        <div class="absolute top-0 right-0 bg-amber-500 text-white text-[10px] font-bold px-3 py-1 rounded-bl-lg uppercase tracking-wider">
                            Kinetic Shunt (Route B)
                        </div>
                        <div>
                            <h3 class="text-lg font-bold text-slate-900 mb-2">AD-mix-α Cascade & Kinetic γ-Lactone Shunt</h3>
                            <div class="bg-white/80 p-3 rounded-lg border border-amber-200 mb-4 font-mono text-xs text-slate-700">
                                Tosylate 21 + AD-mix-α → 73% Naphthofuranone 22 (Exclusive 5-membered lactone)
                            </div>
                            <p class="text-xs text-slate-600 leading-relaxed mb-3">
                                <strong>Theoretical Goal:</strong> Dihydroxylation → 6-<em>exo</em>-trig lactonization onto C1 methyl ester → intramolecular 5-<em>exo</em>-tet S<sub>N</sub>2 displacement of C12 tosylate.
                            </p>
                            <p class="text-xs text-slate-600 leading-relaxed">
                                <strong>Kinetic Reality:</strong> Upon dihydroxylation, the benzylic C4-OH is positioned rigid and <em>ortho</em> to the C1 methyl ester. Rapid intramolecular 5-<em>exo</em>-trig attack by C4-OH onto the C1 ester forms the 5-membered γ-lactone <strong>22</strong> instantly, completely outcompeting S<sub>N</sub>2 displacement on the C12 tosylate.
                            </p>
                        </div>
                        <div class="mt-4 pt-3 border-t border-amber-200/60 flex items-center justify-between text-xs font-semibold text-amber-800">
                            <span>Key Insight: Tetrahydrofuran must be closed BEFORE lactonization</span>
                            <span class="text-amber-700 font-bold">Outcome: Trapped γ-Lactone 22</span>
                        </div>
                    </div>

                </div>
            </div>
        </section>

        <!-- SECTION 4: Successful Total Synthesis Endgame (Route C) -->
        <section id="endgame" class="scroll-mt-20">
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-6 sm:p-8">
                <div class="max-w-3xl mb-8">
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight flex items-center gap-2">
                        <span>🏆</span> 4. Successful Total Synthesis Endgame (Route C)
                    </h2>
                    <p class="mt-3 text-slate-600 text-sm sm:text-base leading-relaxed">
                        To bypass the kinetic γ-lactone shunt, the successful endgame decoupled tetrahydrofuran closure from lactone installation. The sequence features a <strong>ligand-modified Upjohn dihydroxylation–S<sub>N</sub>2 etherification cascade</strong>, a <strong>molybdenum-mediated carbonylative lactonization</strong>, and a regioselective <strong>LiCl-promoted <em>peri</em>-demethylation</strong>.
                    </p>
                </div>

                <!-- Upjohn Ligand Control Simulator Grid -->
                <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center bg-slate-900 text-white p-6 rounded-2xl mb-10">
                    <div class="lg:col-span-5 space-y-4">
                        <span class="text-xs font-semibold uppercase tracking-wider text-amber-400 bg-amber-500/10 px-2.5 py-1 rounded border border-amber-500/20">
                            Stereoselective Catalyst Control
                        </span>
                        <h3 class="text-xl font-bold text-white">Ligand-Controlled Upjohn Dihydroxylation</h3>
                        <p class="text-xs text-slate-300 leading-relaxed">
                            Because C12 is separated from the C3=C4 alkene by a flexible methylene unit, achiral Upjohn dihydroxylation gives a 1:1 mixture of tetrahydrofurans. Introducing cinchona alkaloid ligands restores catalyst control to selectively access natural 4,12-<em>trans</em> or 4,12-<em>cis</em> cores.
                        </p>

                        <!-- Dynamic Ligand Selector Buttons -->
                        <div class="space-y-2 pt-2">
                            <button onclick="updateUpjohnLigand('dhq')" id="btn-dhq" class="w-full text-left p-3 rounded-lg border text-xs font-semibold transition-all bg-amber-500/20 border-amber-400 text-amber-200">
                                🔹 (DHQ)₂PHAL Ligand (10 mol%)<br>
                                <span class="text-[10px] text-slate-300 font-normal">Favors Natural 4,12-trans (24a) — Yield 68%, dr 4:1</span>
                            </button>
                            <button onclick="updateUpjohnLigand('dhqd')" id="btn-dhqd" class="w-full text-left p-3 rounded-lg border text-xs font-semibold transition-all bg-slate-800 border-slate-700 text-slate-300 hover:border-slate-500">
                                🔸 (DHQD)₂PHAL Ligand (10 mol%)<br>
                                <span class="text-[10px] text-slate-400 font-normal">Favors Epimeric 4,12-cis (24b) — Yield 68%, dr 1:4</span>
                            </button>
                            <button onclick="updateUpjohnLigand('achiral')" id="btn-achiral" class="w-full text-left p-3 rounded-lg border text-xs font-semibold transition-all bg-slate-800 border-slate-700 text-slate-300 hover:border-slate-500">
                                ⚪ Achiral Upjohn (OsO₄ / NMO)<br>
                                <span class="text-[10px] text-slate-400 font-normal">No Ligand Control — Yield 97%, dr 1:1</span>
                            </button>
                        </div>
                    </div>

                    <!-- Donut Chart Container for Upjohn -->
                    <div class="lg:col-span-7 bg-slate-800/80 p-5 rounded-xl border border-slate-700">
                        <div class="flex items-center justify-between mb-3">
                            <h4 class="text-sm font-bold text-slate-200" id="upjohn-chart-title">Diastereomeric Ratio (24a : 24b) with (DHQ)₂PHAL</h4>
                        </div>
                        <div class="chart-container">
                            <canvas id="upjohnChart"></canvas>
                        </div>
                        <div id="upjohn-desc" class="mt-3 text-xs text-slate-300 bg-slate-900/60 p-3 rounded border border-slate-700">
                            (DHQ)₂PHAL dihydroxylation occurs preferentially from the <em>re</em>-face, giving S<sub>N</sub>2 inversion at C12 to yield <strong>24a</strong> (3,4-<em>cis</em>-4,12-<em>trans</em>) as the major isomer.
                        </div>
                    </div>
                </div>

                <!-- Interactive Step-by-Step Walkthrough (Route C Sequence) -->
                <div class="space-y-4">
                    <h3 class="text-lg font-bold text-slate-800">Route C Sequential Step Walkthrough</h3>
                    
                    <!-- Stepper Nav Buttons -->
                    <div class="flex flex-wrap gap-2 text-xs font-semibold">
                        <button onclick="setRouteCStep(1)" id="step-btn-1" class="step-nav-btn px-3 py-2 rounded-lg border bg-amber-600 text-white border-amber-600 shadow-sm">1. Desilylation & Tosylation</button>
                        <button onclick="setRouteCStep(2)" id="step-btn-2" class="step-nav-btn px-3 py-2 rounded-lg border bg-white text-slate-700 border-slate-300 hover:border-amber-400">2. Upjohn / S<sub>N</sub>2 Etherification</button>
                        <button onclick="setRouteCStep(3)" id="step-btn-3" class="step-nav-btn px-3 py-2 rounded-lg border bg-white text-slate-700 border-slate-300 hover:border-amber-400">3. Saponification & Iodination</button>
                        <button onclick="setRouteCStep(4)" id="step-btn-4" class="step-nav-btn px-3 py-2 rounded-lg border bg-white text-slate-700 border-slate-300 hover:border-amber-400">4. Mo(CO)₆ Carbonylative Lactonization</button>
                        <button onclick="setRouteCStep(5)" id="step-btn-5" class="step-nav-btn px-3 py-2 rounded-lg border bg-white text-slate-700 border-slate-300 hover:border-amber-400">5. LiCl Peri-Demethylation</button>
                    </div>

                    <!-- Step Content Card -->
                    <div id="routeC-step-card" class="bg-amber-50/40 border border-amber-200/80 rounded-xl p-5 space-y-3">
                        <!-- Populated dynamically via JS -->
                    </div>
                </div>

            </div>
        </section>

        <!-- SECTION 5: Comprehensive Synthetic Data Matrix -->
        <section id="matrix" class="scroll-mt-20">
            <div class="bg-white rounded-2xl shadow-sm border border-slate-200/80 p-6 sm:p-8">
                <div class="max-w-3xl mb-6">
                    <h2 class="text-2xl sm:text-3xl font-bold text-slate-900 tracking-tight flex items-center gap-2">
                        <span>📊</span> 5. Complete Synthetic Data Matrix & Reaction Archive
                    </h2>
                    <p class="mt-3 text-slate-600 text-sm sm:text-base leading-relaxed">
                        Search and filter all reaction steps, key reagents, yields, physical state, and analytical properties throughout the total synthesis campaign.
                    </p>
                </div>

                <!-- Search & Category Filters -->
                <div class="flex flex-col sm:flex-row items-center justify-between gap-4 mb-4">
                    <input type="text" id="matrix-search" onkeyup="filterMatrixTable()" placeholder="🔍 Search reagents, intermediate numbers, or transformations..." class="w-full sm:w-80 px-3 py-2 text-xs border border-slate-300 rounded-lg focus:ring-2 focus:ring-amber-500 focus:outline-none">
                    <div class="flex items-center gap-2 text-xs w-full sm:w-auto">
                        <span class="text-slate-500 font-medium">Phase:</span>
                        <select id="matrix-phase-filter" onchange="filterMatrixTable()" class="border border-slate-300 rounded-lg px-2 py-1.5 bg-white text-xs font-medium focus:ring-2 focus:ring-amber-500">
                            <option value="all">All Synthetic Phases</option>
                            <option value="Fragment 1">Fragment 1 (Naphthaldehyde)</option>
                            <option value="Fragment 2">Fragment 2 (PT-Sulfone)</option>
                            <option value="Route A (Failed)">Route A (Failed Iodine)</option>
                            <option value="Route B (Failed)">Route B (Failed Lactone)</option>
                            <option value="Endgame (Route C)">Endgame Route C</option>
                        </select>
                    </div>
                </div>

                <!-- Comprehensive Data Table -->
                <div class="overflow-x-auto border border-slate-200 rounded-xl bg-white shadow-sm">
                    <table class="w-full text-left text-xs">
                        <thead class="bg-slate-800 text-white uppercase font-semibold text-[10px] tracking-wider">
                            <tr>
                                <th class="px-3 py-3">Phase</th>
                                <th class="px-3 py-3">Transformation</th>
                                <th class="px-3 py-3">Key Reagents & Conditions</th>
                                <th class="px-3 py-3">Yield</th>
                                <th class="px-3 py-3">Analytical / Physical Data</th>
                            </tr>
                        </thead>
                        <tbody id="matrix-tbody" class="divide-y divide-slate-100 font-mono text-[11px]">
                            <!-- Populated via JS -->
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-8 border-t border-slate-800 text-xs text-center">
        <div class="max-w-7xl mx-auto px-4">
            <p class="mb-2">Lasionectrin Total Synthesis & Stereochemical Revision Explorer • Generated for Research Synthesis Exploration</p>
            <p class="text-slate-500">Based on primary literature by Poral, Furkert, Brimble et al. (University of Auckland) & El Aouad, Reyes et al. (Fundación MEDINA).</p>
        </div>
    </footer>

    <!-- JavaScript Application Logic -->
    <script>
        // --- DATA STORE ---
        const STEREOSPEC_DATA = {
            nat: {
                title: "Natural / Synthetic (-)-Lasionectrin (1)",
                config: "(3S, 4S, 12S)",
                relConfig: "3,4-cis-4,12-trans",
                rotation: "-138 (c 0.16, MeOH) [Natural: -43.8]",
                retention: "14.39 min (Chiralpak AD-H)",
                ee: "98% ee",
                nmr: "CD₃OD: H3 (δ 5.24, t), H4 (δ 4.93, d), H12 (δ 4.33, m) | CDCl₃: H3 (δ 5.18), H4 (δ 4.88), H12 (δ 4.40)",
                noe: "No through-space H3–H12 NOESY correlation observed across the convex face.",
                notes: "The true natural structure. Depressed magnitude in natural sample (-43.8 vs -138) reflects minor fermentation impurities or scalemic fungal biosynthesis."
            },
            plus1: {
                title: "Synthetic (+)-Lasionectrin (1)",
                config: "(3R, 4R, 12R)",
                relConfig: "3,4-cis-4,12-trans",
                rotation: "+148 (c 0.17, MeOH)",
                retention: "20.38 min (Chiralpak AD-H)",
                ee: "97% ee",
                nmr: "CDCl₃: H3 (δ 5.18, t, J = 5.4 Hz), H4 (δ 4.88, d, J = 2.6 Hz), H12 (δ 4.40, m)",
                noe: "Identical NMR chemical shifts to natural (-)-1, but opposite sign of optical rotation.",
                notes: "Originally proposed absolute structure. Proved to be the enantiomer of natural lasionectrin."
            },
            minusEpi: {
                title: "Synthetic (-)-12-epi-Lasionectrin (12-epi-1)",
                config: "(3R, 4R, 12S)",
                relConfig: "3,4-cis-4,12-cis",
                rotation: "-192 (c 0.13, CHCl₃)",
                retention: "15.67 min (Chiralpak AD-H)",
                ee: "97% ee",
                nmr: "CDCl₃: H3 (δ 5.10, dd, J = 5.5, 2.7 Hz), H4 (δ 4.66, d, J = 2.7 Hz), H12 (δ 4.17, m)",
                noe: "Strong through-space H3–H12 NOESY correlation on the concave α-face.",
                notes: "Exhibits diagnostic upfield shifts for H3, H4, and H12 due to 4,12-cis geometry."
            },
            plusEpi: {
                title: "Synthetic (+)-12-epi-Lasionectrin (12-epi-1)",
                config: "(3S, 4S, 12R)",
                relConfig: "3,4-cis-4,12-cis",
                rotation: "+197 (c 0.13, CHCl₃)",
                retention: "21.96 min (Chiralpak AD-H)",
                ee: "99% ee",
                nmr: "CDCl₃: H3 (δ 5.10, dd), H4 (δ 4.66, d), H12 (δ 4.17, m)",
                noe: "Strong H3–H12 NOESY correlation.",
                notes: "Enantiomer of 12-epi-1; demonstrates that (12R) configuration forces strongly positive (+) rotation."
            }
        };

        const OLEFINATION_DATA = [
            { entry: 1, sub: "11a (TBS)", cond: "KHMDS, DME", add: "None", temp: "-78 °C → rt", yield: 0, ez: "—" },
            { entry: 2, sub: "11a (TBS)", cond: "LHMDS, THF", add: "None", temp: "-78 °C → rt", yield: 13, ez: "94:6" },
            { entry: 3, sub: "11a (TBS)", cond: "LHMDS, THF", add: "LiBr", temp: "-78 °C → rt", yield: 71, ez: "94:6" },
            { entry: 4, sub: "11a (TBS)", cond: "LHMDS, DME", add: "LiBr", temp: "-78 °C → rt", yield: 69, ez: "90:10" },
            { entry: 5, sub: "11a (TBS)", cond: "KHMDS, THF", add: "LiBr", temp: "-78 °C → rt", yield: 60, ez: "98:2" },
            { entry: 6, sub: "11a (TBS)", cond: "KHMDS, THF", add: "LiCl (1.5 eq)", temp: "-78 °C → rt", yield: 94, ez: "98:2" },
            { entry: 7, sub: "11b (Ac)", cond: "KHMDS, THF", add: "LiCl (1.5 eq)", temp: "-78 °C → rt", yield: 75, ez: "98:2" },
            { entry: 8, sub: "11b (Ac)", cond: "KHMDS, THF", add: "LiCl (1.2 eq)", temp: "Inverse, -20 °C → 0 °C", yield: 98, ez: "98:2" }
        ];

        const ROUTEC_STEPS = {
            1: {
                title: "Step 1: Fluoride Desilylation & Chlor-Suppressed Tosylation",
                reagents: "1. TBAF, AcOH, THF, 55 °C, 12 h (82%) | 2. TsCl (5.0 eq), DMAP, CH₂Cl₂/Pyridine (5:3), rt, 16 h (96%)",
                product: "Secondary Alkene Tosylate (23)",
                yield: "79% over 2 steps",
                desc: "Cleaving the aliphatic TBS ether of 16b yielded alcohol S8. Conducting subsequent tosylation in dilute CH₂Cl₂/pyridine suppressed competitive chloride nucleophilic displacement, elevating yield from 56% to 96%."
            },
            2: {
                title: "Step 2: Ligand-Modified Upjohn Dihydroxylation / S_N2 Cascade",
                reagents: "OsO₄ (5 mol%), NMO (2.1 eq), (DHQ)₂PHAL (10 mol%), Acetone/H₂O (1:1), rt, 24 h",
                product: "Inseparable 4:1 Mixture of Tetrahydrofurans 24a/24b",
                yield: "68% isolated yield (4:1 dr favoring 24a)",
                desc: "Homogeneous Upjohn dihydroxylation across the alkene triggers spontaneous in situ 5-exo-tet S_N2 displacement of the C12 tosylate by the benzylic C4-OH. (DHQ)₂PHAL directs attack to give natural 4,12-trans core 24a."
            },
            3: {
                title: "Step 3: Phenolic Saponification & Regioselective Ortho-Iodination",
                reagents: "1. LiOH·H₂O (0.6 eq), MeOH/H₂O (5:1), rt, 2 h (95%) | 2. Morpholine·I₂ (1.5 eq), CH₂Cl₂, 0 °C → rt, 15 min (83%)",
                product: "Iodonaphthols 25a / 25b",
                yield: "79% over 2 steps",
                desc: "Mild saponification cleaves the phenolic acetate. Morpholine-iodine complex directs electrophilic iodination cleanly ortho to C9-OH at position C1, confirmed by sharp downfield NMR shift of phenolic proton to δ 10.19 ppm."
            },
            4: {
                title: "Step 4: Molybdenum-Mediated Carbonylative Lactonization",
                reagents: "Pd(OAc)₂ (1.2 eq), Mo(CO)₆ (2.2 eq), 1,4-Dioxane, 90 °C, 16 h",
                product: "Naphthopyrone Methyl Ethers S10a (trans, 32%) & S10b (cis, 31%)",
                yield: "63% combined yield (Chromatographically separated)",
                desc: "Using Mo(CO)₆ as a solid in situ CO generator eliminates gaseous CO pressure and exogenous amine bases, preventing protodehalogenation. Palladium-catalyzed CO insertion is trapped by C3-OH to forge the δ-lactone."
            },
            5: {
                title: "Step 5: Regioselective LiCl-Promoted Peri-Demethylation Endgame",
                reagents: "LiCl (4.5 eq), NMP, 160 °C, 5 h",
                product: "Lasionectrin (1) [from S10a] & 12-epi-Lasionectrin [from S10b]",
                yield: "47% yield for (+)-1 / (-)-1; 54% for epi-1",
                desc: "Li⁺ coordinates between C9-phenoxide and peri-C8-methoxy oxygen, selectively activating the C8-O-CH₃ bond toward S_N2 attack by chloride ion while leaving the isolated C6-methoxy group completely intact."
            }
        };

        const MATRIX_DATA = [
            { phase: "Fragment 1", trans: "6 + 7 → 8", cond: "NaH (1.5 eq), THF, 0 °C, 1 h", yield: "73%", data: "Yellow oil; HRMS [M+H]⁺ 351.1797" },
            { phase: "Fragment 1", trans: "8 → 10", cond: "Neat TFA, reflux, 1 h", yield: "83%", data: "Pale yellow solid; mp 138–140 °C; Ethyl ester" },
            { phase: "Fragment 1", trans: "10 → S1 → S3 → 11a", cond: "1. TBSCl, Py; 2. LiAlH₄; 3. IBX (65 °C)", yield: "66% (3 steps)", data: "Yellow solid; mp 107–109 °C" },
            { phase: "Fragment 1", trans: "10 → S2 → S4 → 11b", cond: "1. LiAlH₄; 2. IBX; 3. Ac₂O, DMAP, Py", yield: "75–77% (3 steps)", data: "Yellow solid; mp 144–146 °C" },
            { phase: "Fragment 2", trans: "12 → 13 → 15", cond: "1. Me₃SOI, t-BuOK; 2. PT-SH 14, LiBr", yield: "30% (4 steps)", data: "Yellow oil; 98.4–99% ee (Chiralpak AD-H)" },
            { phase: "Fragment 2", trans: "15 → S5 → 5", cond: "1. TBSCl; 2. (NH₄)₆Mo₇O₂₄, H₂O₂, EtOH", yield: "92% (2 steps)", data: "Colorless oil; (3S) [α]D = +2.8" },
            { phase: "Route A (Failed)", trans: "16a → 17 → 18 → 19", cond: "1. DBU; 2. Morph·I₂; 3. Ac₂O; 4. Pd(OAc)₂, CO", yield: "53% (4 steps)", data: "19 + PIDA/PIFA → 0% (Decomposed)" },
            { phase: "Route B (Failed)", trans: "19 → S7 → 21 → 22", cond: "1. TBAF; 2. TsCl; 3. AD-mix-α", yield: "73% (22)", data: "Gives 5-membered γ-lactone 22 exclusively" },
            { phase: "Endgame (Route C)", trans: "11b + 5 → 16b", cond: "KHMDS, LiCl, THF, -20 °C, inverse add", yield: "98%", data: "Clear yellow oil; E:Z = 98:2; [α]D = +12.1" },
            { phase: "Endgame (Route C)", trans: "16b → S8 → 23", cond: "1. TBAF, AcOH, 55 °C; 2. TsCl, CH₂Cl₂/Py", yield: "79% (2 steps)", data: "White solid; mp 129–131 °C; [α]D = +25.3" },
            { phase: "Endgame (Route C)", trans: "23 → 24a/24b", cond: "OsO₄, NMO, Acetone/H₂O + Ligand", yield: "68%", data: "4:1 dr ((DHQ)₂PHAL) / 1:4 dr ((DHQD)₂PHAL)" },
            { phase: "Endgame (Route C)", trans: "24a/b → S9a/b → 25a/b", cond: "1. LiOH·H₂O; 2. Morpholine·I₂, CH₂Cl₂", yield: "79% (2 steps)", data: "White solid; C9-OH at δ 10.19 ppm" },
            { phase: "Endgame (Route C)", trans: "25a/b → S10a + S10b", cond: "Pd(OAc)₂, Mo(CO)₆, dioxane, 90 °C", yield: "63%", data: "Separable S10a (32%) & S10b (31%)" },
            { phase: "Endgame (Route C)", trans: "S10a → 1; S10b → 12-epi-1", cond: "LiCl (4.5 eq), NMP, 160 °C, 5 h", yield: "47% (1); 54% (epi)", data: "1: mp 120–123 °C; 12-epi-1: mp 149–152 °C" }
        ];

        // --- CHART JS INSTANCES ---
        let stereoisomerChart, olefinationChart, upjohnChart;

        document.addEventListener("DOMContentLoaded", () => {
            initStereoChart();
            initOlefinationChart();
            initUpjohnChart();
            
            // Render initial state components
            updateStereoInspector('nat');
            renderOlefinationTable(OLEFINATION_DATA);
            setRouteCStep(1);
            renderMatrixTable(MATRIX_DATA);

            // Mobile menu toggle
            document.getElementById('mobile-menu-btn').addEventListener('click', () => {
                const menu = document.getElementById('mobile-menu');
                menu.classList.toggle('hidden');
            });
        });

        // 1. Stereoisomer Chart (Horizontal Bar Chart)
        function initStereoChart() {
            const ctx = document.getElementById('stereoisomerChart').getContext('2d');
            stereoisomerChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: [
                        'Nat / Syn (-)-1 (3S,4S,12S)',
                        'Syn (+)-1 (3R,4R,12R)',
                        'Syn (-)-12-epi-1 (3R,4R,12S)',
                        'Syn (+)-12-epi-1 (3S,4S,12R)'
                    ],
                    datasets: [{
                        label: 'Specific Rotation [α]D',
                        data: [-138, 148, -192, 197],
                        backgroundColor: [
                            'rgba(16, 185, 129, 0.85)',
                            'rgba(245, 158, 11, 0.85)',
                            'rgba(59, 130, 246, 0.85)',
                            'rgba(139, 92, 246, 0.85)'
                        ],
                        borderColor: [
                            'rgb(16, 185, 129)',
                            'rgb(245, 158, 11)',
                            'rgb(59, 130, 246)',
                            'rgb(139, 92, 246)'
                        ],
                        borderWidth: 1.5,
                        borderRadius: 4
                    }]
                },
                options: {
                    indexAxis: 'y',
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { display: false },
                        tooltip: {
                            callbacks: {
                                label: function(context) {
                                    return ` [α]D = ${context.parsed.x} deg`;
                                }
                            }
                        }
                    },
                    scales: {
                        x: {
                            grid: { color: '#e2e8f0' },
                            title: { display: true, text: 'Specific Rotation [α]D (degrees)', font: { size: 11 } }
                        },
                        y: {
                            grid: { display: false },
                            ticks: { font: { size: 10 } }
                        }
                    }
                }
            });
        }

        // 2. Julia-Kocienski Chart
        function initOlefinationChart() {
            const ctx = document.getElementById('olefinationChart').getContext('2d');
            olefinationChart = new Chart(ctx, {
                type: 'bar',
                data: {
                    labels: ['E1 (DME)', 'E2 (THF)', 'E3 (LiBr)', 'E4 (DME/LiBr)', 'E5 (KHMDS/LiBr)', 'E6 (LiCl 1.5)', 'E7 (Ac/LiCl)', 'E8 (Inv Add/LiCl)'],
                    datasets: [{
                        label: 'Yield (%)',
                        data: [0, 13, 71, 69, 60, 94, 75, 98],
                        backgroundColor: [
                            'rgba(239, 68, 68, 0.7)',
                            'rgba(239, 68, 68, 0.7)',
                            'rgba(59, 130, 246, 0.8)',
                            'rgba(59, 130, 246, 0.8)',
                            'rgba(59, 130, 246, 0.8)',
                            'rgba(16, 185, 129, 0.85)',
                            'rgba(245, 158, 11, 0.8)',
                            'rgba(16, 185, 129, 0.95)'
                        ],
                        borderRadius: 4
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: { display: false },
                        tooltip: {
                            callbacks: {
                                label: (ctx) => ` Yield: ${ctx.parsed.y}%`
                            }
                        }
                    },
                    scales: {
                        y: {
                            beginAtZero: true,
                            max: 100,
                            title: { display: true, text: 'Isolated Yield (%)', font: { size: 11 } }
                        },
                        x: {
                            ticks: { font: { size: 10 } }
                        }
                    }
                }
            });
        }

        // 3. Upjohn Donut Chart
        function initUpjohnChart() {
            const ctx = document.getElementById('upjohnChart').getContext('2d');
            upjohnChart = new Chart(ctx, {
                type: 'doughnut',
                data: {
                    labels: ['24a (3,4-cis-4,12-trans)', '24b (3,4-cis-4,12-cis)'],
                    datasets: [{
                        data: [80, 20],
                        backgroundColor: ['#f59e0b', '#3b82f6'],
                        borderWidth: 2,
                        borderColor: '#1e293b'
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: {
                        legend: {
                            position: 'bottom',
                            labels: { color: '#f8fafc', font: { size: 11 } }
                        }
                    },
                    cutout: '65%'
                }
            });
        }

        // --- INTERACTIVE EVENT HANDLERS ---

        function updateStereoInspector(key) {
            const data = STEREOSPEC_DATA[key];
            const box = document.getElementById('stereo-details-box');
            
            // Highlight active button
            document.querySelectorAll('.stereo-btn').forEach(btn => {
                btn.classList.remove('bg-emerald-600', 'text-white', 'border-emerald-600');
                btn.classList.add('bg-white', 'text-slate-700', 'border-slate-300');
            });
            const activeBtn = document.getElementById(`btn-stereo-${key}`);
            if(activeBtn) {
                activeBtn.classList.remove('bg-white', 'text-slate-700', 'border-slate-300');
                activeBtn.classList.add('bg-emerald-600', 'text-white', 'border-emerald-600');
            }

            box.innerHTML = `
                <div class="font-bold text-sm text-slate-900 border-b pb-1 flex justify-between items-center">
                    <span>${data.title}</span>
                    <span class="text-xs font-mono bg-amber-100 text-amber-900 px-2 py-0.5 rounded">${data.config}</span>
                </div>
                <div class="grid grid-cols-2 gap-2 pt-1">
                    <div><span class="font-semibold text-slate-500">Relative Config:</span> ${data.relConfig}</div>
                    <div><span class="font-semibold text-slate-500">Optical Rotation [α]<sub>D</sub>:</span> <span class="font-bold text-emerald-700">${data.rotation}</span></div>
                    <div><span class="font-semibold text-slate-500">Chiral HPLC (t<sub>R</sub>):</span> ${data.retention}</div>
                    <div><span class="font-semibold text-slate-500">Enantiopurity:</span> ${data.ee}</div>
                </div>
                <div class="bg-slate-50 p-2 rounded border border-slate-200">
                    <span class="font-semibold text-slate-700">Ring-Junction ¹H NMR Fingerprint:</span>
                    <p class="font-mono text-[11px] text-slate-800 mt-0.5">${data.nmr}</p>
                </div>
                <div>
                    <span class="font-semibold text-slate-700">2D NOESY Correlation:</span> ${data.noe}
                </div>
                <div class="text-slate-500 italic text-[11px] border-t pt-1">
                    ${data.notes}
                </div>
            `;
        }

        function renderOlefinationTable(items) {
            const tbody = document.getElementById('olefination-tbody');
            tbody.innerHTML = items.map(i => `
                <tr class="hover:bg-slate-50 transition-colors">
                    <td class="px-3 py-2 font-semibold text-slate-800">${i.sub}</td>
                    <td class="px-3 py-2">${i.cond}</td>
                    <td class="px-3 py-2 ${i.add !== 'None' ? 'font-bold text-amber-700' : 'text-slate-400'}">${i.add}</td>
                    <td class="px-3 py-2 font-bold ${i.yield >= 80 ? 'text-emerald-600' : (i.yield === 0 ? 'text-red-500' : 'text-slate-700')}">${i.yield}%</td>
                    <td class="px-3 py-2">${i.ez}</td>
                </tr>
            `).join('');
        }

        function filterOlefinationTable() {
            const val = document.getElementById('olefination-filter').value;
            let filtered = OLEFINATION_DATA;
            if(val === '11a') filtered = OLEFINATION_DATA.filter(i => i.sub.includes('11a'));
            if(val === '11b') filtered = OLEFINATION_DATA.filter(i => i.sub.includes('11b'));
            if(val === 'halide') filtered = OLEFINATION_DATA.filter(i => i.add !== 'None');
            renderOlefinationTable(filtered);
        }

        function updateUpjohnLigand(ligand) {
            const title = document.getElementById('upjohn-chart-title');
            const desc = document.getElementById('upjohn-desc');
            
            // Reset buttons
            ['dhq', 'dhqd', 'achiral'].forEach(l => {
                const btn = document.getElementById(`btn-${l}`);
                btn.className = "w-full text-left p-3 rounded-lg border text-xs font-semibold transition-all bg-slate-800 border-slate-700 text-slate-300 hover:border-slate-500";
            });

            if(ligand === 'dhq') {
                document.getElementById('btn-dhq').className = "w-full text-left p-3 rounded-lg border text-xs font-semibold transition-all bg-amber-500/20 border-amber-400 text-amber-200";
                upjohnChart.data.datasets[0].data = [80, 20];
                upjohnChart.update();
                title.innerText = "Diastereomeric Ratio (24a : 24b) with (DHQ)₂PHAL";
                desc.innerHTML = "(DHQ)₂PHAL directs dihydroxylation from the <em>re</em>-face, giving stereospecific S_N2 inversion at C12 to yield <strong>24a</strong> (4,12-trans) as major (dr 4:1, 68% yield).";
            } else if(ligand === 'dhqd') {
                document.getElementById('btn-dhqd').className = "w-full text-left p-3 rounded-lg border text-xs font-semibold transition-all bg-amber-500/20 border-amber-400 text-amber-200";
                upjohnChart.data.datasets[0].data = [20, 80];
                upjohnChart.update();
                title.innerText = "Diastereomeric Ratio (24a : 24b) with (DHQD)₂PHAL";
                desc.innerHTML = "The pseudoenantiomeric ligand (DHQD)₂PHAL inverts facial selectivity to favor <strong>24b</strong> (4,12-cis) as major (dr 1:4, 68% yield).";
            } else if(ligand === 'achiral') {
                document.getElementById('btn-achiral').className = "w-full text-left p-3 rounded-lg border text-xs font-semibold transition-all bg-amber-500/20 border-amber-400 text-amber-200";
                upjohnChart.data.datasets[0].data = [50, 50];
                upjohnChart.update();
                title.innerText = "Diastereomeric Ratio (24a : 24b) without Ligand";
                desc.innerHTML = "Achiral Upjohn conditions (OsO₄/NMO) yield an inseparable 1:1 mixture of diastereomers in 97% combined yield due to negligible substrate facial bias.";
            }
        }

        function setRouteCStep(step) {
            const data = ROUTEC_STEPS[step];
            const card = document.getElementById('routeC-step-card');
            
            // Update nav button active states
            document.querySelectorAll('.step-nav-btn').forEach((btn, idx) => {
                if(idx + 1 === step) {
                    btn.className = "step-nav-btn px-3 py-2 rounded-lg border bg-amber-600 text-white border-amber-600 shadow-sm text-xs font-semibold";
                } else {
                    btn.className = "step-nav-btn px-3 py-2 rounded-lg border bg-white text-slate-700 border-slate-300 hover:border-amber-400 text-xs font-semibold";
                }
            });

            card.innerHTML = `
                <div class="flex items-center justify-between border-b border-amber-200/80 pb-2">
                    <h4 class="font-bold text-slate-900 text-sm">${data.title}</h4>
                    <span class="text-xs bg-amber-500 text-white font-bold px-2 py-0.5 rounded">${data.yield}</span>
                </div>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-3 text-xs">
                    <div>
                        <span class="font-semibold text-slate-500">Key Reagents & Conditions:</span>
                        <div class="font-mono bg-white p-2 rounded border border-amber-200 mt-1 text-slate-800">${data.reagents}</div>
                    </div>
                    <div>
                        <span class="font-semibold text-slate-500">Key Intermediate / Product:</span>
                        <div class="font-semibold text-amber-900 bg-amber-100/60 p-2 rounded border border-amber-200 mt-1">${data.product}</div>
                    </div>
                </div>
                <p class="text-xs text-slate-600 leading-relaxed pt-1">${data.desc}</p>
            `;
        }

        function renderMatrixTable(items) {
            const tbody = document.getElementById('matrix-tbody');
            tbody.innerHTML = items.map(i => `
                <tr class="hover:bg-slate-50 transition-colors">
                    <td class="px-3 py-2 font-bold text-slate-700">${i.phase}</td>
                    <td class="px-3 py-2 font-semibold text-amber-900">${i.trans}</td>
                    <td class="px-3 py-2">${i.cond}</td>
                    <td class="px-3 py-2 font-bold text-emerald-600">${i.yield}</td>
                    <td class="px-3 py-2 text-slate-500">${i.data}</td>
                </tr>
            `).join('');
        }

        function filterMatrixTable() {
            const query = document.getElementById('matrix-search').value.toLowerCase();
            const phase = document.getElementById('matrix-phase-filter').value;

            let filtered = MATRIX_DATA.filter(item => {
                const matchesPhase = (phase === 'all' || item.phase === phase);
                const matchesSearch = (
                    item.phase.toLowerCase().includes(query) ||
                    item.trans.toLowerCase().includes(query) ||
                    item.cond.toLowerCase().includes(query) ||
                    item.data.toLowerCase().includes(query)
                );
                return matchesPhase && matchesSearch;
            });

            renderMatrixTable(filtered);
        }
    </script>
</body>
</html>
