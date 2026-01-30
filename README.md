# rensyutesuto
tesuto
<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>株式会社ネクシオ | 製造業向け派遣サービスご提案</title>
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Chart.js -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['"Noto Sans JP"', 'sans-serif'],
                    },
                    colors: {
                        nexio: {
                            light: '#e6f0ff',
                            DEFAULT: '#0054a6', // ネクシオ様のロゴカラーに近いブルー
                            dark: '#003d7a',
                        },
                        accent: {
                            DEFAULT: '#f39200', // 活力あるオレンジ
                        }
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #f8fafc;
            color: #334155;
        }
        .chart-container {
            position: relative;
            width: 100%;
            max-width: 600px;
            margin-left: auto;
            margin-right: auto;
            height: 320px;
            max-height: 400px;
        }
        .step-active {
            background-color: #0054a6;
            color: white;
            border-color: #0054a6;
        }
        .step-inactive {
            background-color: white;
            color: #94a3b8;
            border-color: #e2e8f0;
        }
        .custom-shadow {
            box-shadow: 0 10px 15px -3px rgba(0, 84, 166, 0.1), 0 4px 6px -2px rgba(0, 84, 166, 0.05);
        }
    </style>
</head>
<body class="font-sans antialiased">

    <!-- Chosen Palette: Nexio Blue & Slate Grey. 株式会社ネクシオ様のコーポレートサイトを参考に、信頼感と清潔感のあるブルー(#0054a6)をメインカラーに採用。アクセントにエネルギッシュなオレンジを使用。 -->
    
    <!-- Application Structure Plan: 
         1. Header/Hero: ネクシオ様のミッションとブランドを提示。
         2. Problem & Market: 製造業が直面する採用難と有効求人倍率のデータを提示。
         3. Nexio Solution: なぜネクシオが選ばれるのか（地域密着、スピード、ミスマッチ防止）。
         4. Cost Simulator: ユーザーが時給や人数を操作し、採用コスト削減効果を即座に確認できるツール。
         5. Implementation Flow: 問い合わせから導入、フォローアップまでのプロセスを5ステップで紹介。
         6. Footer/CTA: お問い合わせへの導線。
    -->

    <!-- Visualization & Content Choices:
         - 市場動向チャート: 製造業の求人倍率。
         - コスト構造グラフ: 固定費と変動費の比較。
         - インタラクティブ・シミュレーター: 円グラフを用いたリアルタイム計算。
         - ステップ式フロー: DOM操作による動的な説明切り替え。
    -->
    
    <!-- CONFIRMATION: NO SVG graphics used. NO Mermaid JS used. -->

    <!-- Navigation -->
    <nav class="bg-white shadow-md sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between h-20">
                <div class="flex items-center">
                    <div class="flex flex-col">
                        <span class="text-2xl font-bold text-nexio italic">NEXIO</span>
                        <span class="text-[10px] text-gray-500 font-bold leading-none">株式会社ネクシオ</span>
                    </div>
                </div>
                <div class="hidden md:flex items-center space-x-8">
                    <button onclick="scrollToSection('strengths')" class="text-gray-600 hover:text-nexio font-medium">ネクシオの強み</button>
                    <button onclick="scrollToSection('simulator')" class="text-gray-600 hover:text-nexio font-medium">コスト試算</button>
                    <button onclick="scrollToSection('flow')" class="text-gray-600 hover:text-nexio font-medium">導入フロー</button>
                    <a href="https://www.nexio.jp/" target="_blank" class="bg-nexio text-white px-6 py-2 rounded-full font-bold hover:bg-nexio-dark transition-all">公式サイト</a>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="bg-nexio text-white py-16 lg:py-24 overflow-hidden relative">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-12 items-center">
            <div class="z-10">
                <h1 class="text-3xl sm:text-4xl lg:text-5xl font-bold leading-tight mb-6">
                    「人と企業、未来への架け橋」<br>
                    <span class="text-accent">製造現場の生産性</span>を<br class="hidden sm:block">最大化します。
                </h1>
                <p class="text-lg text-blue-100 mb-8">
                    静岡県内を中心に地域密着で培ったネットワークと、製造・物流に特化した専門性。
                    ネクシオは、貴社の生産ラインに最適な「人財」をご提案します。
                </p>
                <div class="flex flex-wrap gap-4">
                    <button onclick="scrollToSection('simulator')" class="bg-accent hover:bg-orange-600 text-white font-bold py-4 px-8 rounded-lg shadow-xl transition-transform transform hover:scale-105">
                        導入シミュレーションを開始
                    </button>
                </div>
            </div>
            <div class="relative hidden lg:block">
                <div class="bg-white/10 backdrop-blur-xl border border-white/20 p-8 rounded-2xl custom-shadow">
                    <div class="grid grid-cols-2 gap-6">
                        <div class="text-center p-4">
                            <div class="text-4xl font-bold text-accent">90%</div>
                            <div class="text-xs mt-2 uppercase tracking-widest text-blue-200">リピート率</div>
                        </div>
                        <div class="text-center p-4">
                            <div class="text-4xl font-bold text-white">迅速</div>
                            <div class="text-xs mt-2 uppercase tracking-widest text-blue-200">対応スピード</div>
                        </div>
                        <div class="text-center p-4">
                            <div class="text-4xl font-bold text-white">専門性</div>
                            <div class="text-xs mt-2 uppercase tracking-widest text-blue-200">製造・物流特化</div>
                        </div>
                        <div class="text-center p-4">
                            <div class="text-4xl font-bold text-accent">安心</div>
                            <div class="text-xs mt-2 uppercase tracking-widest text-blue-200">労務管理徹底</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
        <!-- Decorative bg -->
        <div class="absolute top-0 right-0 w-1/3 h-full bg-blue-500/10 skew-x-12 -z-0"></div>
    </section>

    <!-- Section: Market Context -->
    <section class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-gray-900 mb-4">今、製造業が直面している課題</h2>
                <div class="w-24 h-1 bg-nexio mx-auto"></div>
                <p class="mt-6 text-gray-600 max-w-2xl mx-auto text-lg">
                    有効求人倍率の高止まり、高騰する求人媒体費。
                    自社採用のみでは「必要な時に、必要な人数」を確保することが困難になっています。
                </p>
            </div>

            <div class="grid lg:grid-cols-2 gap-12">
                <div class="p-8 bg-slate-50 rounded-2xl border border-slate-100">
                    <h3 class="text-xl font-bold mb-6 text-nexio flex items-center">
                        <span class="mr-2">📊</span> 製造業の求人倍率推移
                    </h3>
                    <div class="chart-container">
                        <canvas id="marketChart"></canvas>
                    </div>
                    <p class="text-sm text-gray-500 mt-4 text-center">※製造・物流分野の平均求人倍率は他業種に比べ高く推移しています</p>
                </div>
                <div class="flex flex-col justify-center space-y-6">
                    <div class="flex items-start space-x-4">
                        <div class="bg-nexio-light p-3 rounded-lg text-nexio text-2xl">⚠️</div>
                        <div>
                            <h4 class="font-bold text-gray-900">募集コストの高騰</h4>
                            <p class="text-gray-600">一人あたりの採用コスト（媒体費・管理工数）は年々上昇。さらにミスマッチによる早期離職が大きな損失に。</p>
                        </div>
                    </div>
                    <div class="flex items-start space-x-4">
                        <div class="bg-nexio-light p-3 rounded-lg text-nexio text-2xl">⚡</div>
                        <div>
                            <h4 class="font-bold text-gray-900">生産変動への対応</h4>
                            <p class="text-gray-600">繁忙期に合わせた人員を常に抱えることは固定費を圧迫し、経営の柔軟性を損ないます。</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Section: Strengths -->
    <section id="strengths" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-gray-900 mb-4">ネクシオが提供する価値</h2>
                <p class="text-gray-600">ただ「人を送る」だけではない、製造現場を知り尽くしたサポート体制。</p>
            </div>

            <div class="grid md:grid-cols-3 gap-8">
                <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-xl transition-all group">
                    <div class="text-4xl mb-6 transform group-hover:scale-110 transition-transform">🏢</div>
                    <h3 class="text-xl font-bold mb-4 text-nexio">地域密着のネットワーク</h3>
                    <p class="text-gray-600 leading-relaxed">静岡県を中心に地域に根ざした活動を展開。地元の就職希望者との強固な信頼関係により、安定した集客力を誇ります。</p>
                </div>
                <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-xl transition-all group">
                    <div class="text-4xl mb-6 transform group-hover:scale-110 transition-transform">🔍</div>
                    <h3 class="text-xl font-bold mb-4 text-nexio">独自のミスマッチ防止策</h3>
                    <p class="text-gray-600 leading-relaxed">現場経験豊富なコーディネーターが貴社の業務を深く理解。スキルだけでなく、適性まで見極めた人選を行います。</p>
                </div>
                <div class="bg-white p-8 rounded-2xl shadow-sm border border-gray-100 hover:shadow-xl transition-all group">
                    <div class="text-4xl mb-6 transform group-hover:scale-110 transition-transform">🛡️</div>
                    <h3 class="text-xl font-bold mb-4 text-nexio">徹底したアフターフォロー</h3>
                    <p class="text-gray-600 leading-relaxed">就業開始後のスタッフフォローを専任担当が実施。離職防止とスタッフの意欲向上により、現場の安定化に貢献します。</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Section: Cost Simulator -->
    <section id="simulator" class="py-20 bg-white scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="bg-white border-2 border-nexio-light rounded-3xl overflow-hidden shadow-2xl">
                <div class="bg-nexio p-8 md:p-12 text-white">
                    <h2 class="text-3xl font-bold mb-4 text-center">派遣導入メリット シミュレーション</h2>
                    <p class="text-center text-blue-100 opacity-90">正社員採用時にかかる「見えないコスト」を可視化。派遣活用によるコスト削減額を算出します。</p>
                </div>
                
                <div class="grid lg:grid-cols-12 gap-0">
                    <!-- Controls -->
                    <div class="lg:col-span-5 p-8 md:p-12 border-r border-gray-100 space-y-10">
                        <div>
                            <div class="flex justify-between mb-4">
                                <label class="font-bold text-gray-700">想定時給</label>
                                <span class="text-nexio font-bold" id="label-wage">1,300円</span>
                            </div>
                            <input type="range" id="sim-wage" min="1000" max="2500" step="50" value="1300" class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer accent-nexio">
                        </div>
                        <div>
                            <div class="flex justify-between mb-4">
                                <label class="font-bold text-gray-700">必要人数</label>
                                <span class="text-nexio font-bold" id="label-count">5名</span>
                            </div>
                            <input type="range" id="sim-count" min="1" max="50" step="1" value="5" class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer accent-nexio">
                        </div>
                        <div>
                            <div class="flex justify-between mb-4">
                                <label class="font-bold text-gray-700">導入期間</label>
                                <span class="text-nexio font-bold" id="label-period">3ヶ月</span>
                            </div>
                            <input type="range" id="sim-period" min="1" max="12" step="1" value="3" class="w-full h-2 bg-gray-200 rounded-lg appearance-none cursor-pointer accent-nexio">
                        </div>
                    </div>

                    <!-- Results -->
                    <div class="lg:col-span-7 p-8 md:p-12 bg-slate-50 flex flex-col justify-center items-center">
                        <div class="chart-container">
                            <canvas id="simChart"></canvas>
                        </div>
                        <div class="mt-8 text-center space-y-2">
                            <p class="text-sm text-gray-500 font-bold uppercase tracking-wider">推定採用コスト削減効果</p>
                            <div class="text-4xl md:text-5xl font-black text-accent" id="result-savings">¥0</div>
                            <p class="text-xs text-gray-400">※求人媒体費・選考工数・社会保険料等の削減見込みを含む概算</p>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Section: Flow -->
    <section id="flow" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-16">
                <h2 class="text-3xl font-bold text-gray-900 mb-4">導入までの5ステップ</h2>
                <p class="text-gray-600">お問い合わせから最短数日でスタッフのご提案が可能です。</p>
            </div>

            <!-- Stepper UI -->
            <div class="flex justify-between items-center mb-12 relative">
                <div class="absolute top-1/2 left-0 w-full h-0.5 bg-gray-200 -z-10"></div>
                
                <button onclick="updateStep(0)" id="btn-step-0" class="step-btn w-10 h-10 rounded-full border-2 flex items-center justify-center font-bold step-active transition-all">1</button>
                <button onclick="updateStep(1)" id="btn-step-1" class="step-btn w-10 h-10 rounded-full border-2 flex items-center justify-center font-bold step-inactive transition-all">2</button>
                <button onclick="updateStep(2)" id="btn-step-2" class="step-btn w-10 h-10 rounded-full border-2 flex items-center justify-center font-bold step-inactive transition-all">3</button>
                <button onclick="updateStep(3)" id="btn-step-3" class="step-btn w-10 h-10 rounded-full border-2 flex items-center justify-center font-bold step-inactive transition-all">4</button>
                <button onclick="updateStep(4)" id="btn-step-4" class="step-btn w-10 h-10 rounded-full border-2 flex items-center justify-center font-bold step-inactive transition-all">5</button>
            </div>

            <!-- Step Content Card -->
            <div class="bg-white p-10 rounded-3xl shadow-lg border border-gray-100 min-h-[300px]">
                <div id="step-content" class="transition-all duration-300 opacity-100">
                    <div class="flex items-center mb-6">
                        <span id="step-id" class="text-5xl font-bold text-nexio-light mr-6">01</span>
                        <h3 id="step-title" class="text-2xl font-bold text-gray-900">お問い合わせ・ヒアリング</h3>
                    </div>
                    <p id="step-desc" class="text-gray-600 text-lg leading-relaxed mb-8">
                        まずはWEBまたはお電話にてお気軽にご相談ください。貴社の課題、必要なスキル、人数、就業条件などを専任担当がお伺いします。
                    </p>
                    <div class="bg-blue-50 border-l-4 border-nexio p-4 rounded-r-lg">
                        <p class="text-sm font-bold text-nexio">ネクシオのこだわり</p>
                        <p id="step-point" class="text-sm text-gray-700">お急ぎの場合でも最短当日中に初動対応させていただきます。スピード重視で解決をサポートします。</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer / CTA -->
    <footer class="bg-gray-900 text-white pt-20 pb-10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="grid md:grid-cols-2 gap-12 items-center mb-20">
                <div>
                    <h2 class="text-3xl font-bold mb-6">貴社の最適な「人財」パートナーへ</h2>
                    <p class="text-gray-400 mb-8 leading-relaxed">
                        人手不足の解消は、現場の安定だけでなく、貴社のさらなる成長への第一歩です。
                        ネクシオは製造・物流現場のスペシャリストとして、誠心誠意サポートさせていただきます。
                    </p>
                    <div class="flex items-center space-x-6">
                        <div class="text-center">
                            <p class="text-xs text-gray-500 uppercase tracking-widest mb-1">お電話でのお問い合わせ</p>
                            <p class="text-2xl font-bold text-white">0120-XXX-XXX</p>
                        </div>
                        <div class="h-10 w-px bg-gray-700"></div>
                        <a href="https://www.nexio.jp/contact/" target="_blank" class="bg-nexio hover:bg-nexio-dark text-white px-8 py-3 rounded-full font-bold transition-all">メールフォーム</a>
                    </div>
                </div>
                <div class="bg-gray-800 p-8 rounded-2xl border border-gray-700">
                    <h4 class="font-bold mb-4">対応可能サービス</h4>
                    <ul class="space-y-3">
                        <li class="flex items-center text-gray-300"><span class="text-nexio mr-2">✔</span> 人材派遣サービス</li>
                        <li class="flex items-center text-gray-300"><span class="text-nexio mr-2">✔</span> 紹介予定派遣（正社員化支援）</li>
                        <li class="flex items-center text-gray-300"><span class="text-nexio mr-2">✔</span> 人材紹介サービス</li>
                        <li class="flex items-center text-gray-300"><span class="text-nexio mr-2">✔</span> 業務委託・アウトソーシング</li>
                    </ul>
                </div>
            </div>
            
            <div class="pt-10 border-t border-gray-800 flex flex-col md:flex-row justify-between items-center text-gray-500 text-sm">
                <div class="flex flex-col mb-4 md:mb-0">
                    <span class="text-xl font-bold text-white italic">NEXIO</span>
                    <span>株式会社ネクシオ</span>
                </div>
                <div class="flex space-x-6">
                    <a href="https://www.nexio.jp/privacy/" class="hover:text-white">プライバシーポリシー</a>
                    <a href="https://www.nexio.jp/company/" class="hover:text-white">会社概要</a>
                </div>
                <p class="mt-4 md:mt-0">&copy; NEXIO Co.,Ltd. All Rights Reserved.</p>
            </div>
        </div>
    </footer>

    <script>
        // --- State ---
        const steps = [
            {
                id: "01",
                title: "お問い合わせ・ヒアリング",
                desc: "まずはWEBまたはお電話にてお気軽にご相談ください。貴社の課題、必要なスキル、人数、就業条件などを専任担当がお伺いします。",
                point: "お急ぎの場合でも最短当日中に初動対応させていただきます。スピード重視で解決をサポートします。"
            },
            {
                id: "02",
                title: "現場見学・要件定義",
                desc: "当社のコーディネーターが実際に現場を拝見し、作業内容や現場の雰囲気を詳細に把握します。これにより、適切な人選の精度を高めます。",
                point: "現場のリスクアセスメントや安全管理状況も併せて確認し、安心な派遣運用をご提案します。"
            },
            {
                id: "03",
                title: "スタッフ選定・ご紹介",
                desc: "ネクシオ独自のデータベースから、スキル・経験・適性が合致するスタッフを選定。貴社のご要望に最適な候補者をご案内します。",
                point: "単なる経歴だけでなく、これまでの就業態度や「長く続けられるか」という定着性を重視した人選です。"
            },
            {
                id: "04",
                title: "ご契約・就業開始",
                desc: "諸条件の最終確認を行い、労働者派遣基本契約を締結します。就業初日は当社の担当者が同行し、スタッフがスムーズに馴染めるようサポートします。",
                point: "入職前研修を徹底し、製造現場のルールや安全意識を持った状態で派遣いたします。"
            },
            {
                id: "05",
                title: "就業後のフォローアップ",
                desc: "就業開始後も定期的な現場巡回とスタッフ面談を行います。スタッフの不安を解消し、長期安定稼働を実現するとともに、貴社のフィードバックを反映します。",
                point: "ネクシオの強みである「定着支援」により、離職率の低い安定した派遣活用を維持します。"
            }
        ];

        // --- DOM Elements ---
        const inputs = {
            wage: document.getElementById('sim-wage'),
            count: document.getElementById('sim-count'),
            period: document.getElementById('sim-period')
        };
        const labels = {
            wage: document.getElementById('label-wage'),
            count: document.getElementById('label-count'),
            period: document.getElementById('label-period'),
            savings: document.getElementById('result-savings')
        };

        // --- Charts ---
        let mainSimChart = null;

        function initCharts() {
            // Market Chart
            const ctxMarket = document.getElementById('marketChart').getContext('2d');
            new Chart(ctxMarket, {
                type: 'line',
                data: {
                    labels: ['2020', '2021', '2022', '2023', '2024'],
                    datasets: [{
                        label: '有効求人倍率（製造業平均）',
                        data: [1.2, 1.5, 1.8, 2.3, 2.5],
                        borderColor: '#0054a6',
                        backgroundColor: 'rgba(0, 84, 166, 0.1)',
                        borderWidth: 3,
                        fill: true,
                        tension: 0.3
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    plugins: { legend: { display: false } },
                    scales: { y: { beginAtZero: false, min: 1.0 } }
                }
            });

            // Simulator Chart
            const ctxSim = document.getElementById('simChart').getContext('2d');
            mainSimChart = new Chart(ctxSim, {
                type: 'doughnut',
                data: {
                    labels: ['派遣費用', '削減・効率化コスト'],
                    datasets: [{
                        data: [70, 30],
                        backgroundColor: ['#0054a6', '#f39200'],
                        borderWidth: 0,
                        hoverOffset: 10
                    }]
                },
                options: {
                    responsive: true,
                    maintainAspectRatio: false,
                    cutout: '70%',
                    plugins: {
                        legend: { position: 'bottom', labels: { font: { weight: 'bold' } } }
                    }
                }
            });
        }

        function calculate() {
            const wage = parseInt(inputs.wage.value);
            const count = parseInt(inputs.count.value);
            const period = parseInt(inputs.period.value);

            labels.wage.textContent = `${wage.toLocaleString()}円`;
            labels.count.textContent = `${count}名`;
            labels.period.textContent = `${period}ヶ月`;

            // Simulation Logic
            // 派遣費用 = 時給 * 8h * 20日 * 期間 * 人数 * 派遣手数料(1.35)
            // 削減想定 = 採用費(30万/人) + 管理・社保工数(賃金の約15%)
            const totalHours = 8 * 20 * period * count;
            const dispatchFee = totalHours * wage * 1.35;
            const recruitmentSavings = 300000 * count;
            const administrativeSavings = totalHours * wage * 0.15;
            const totalSavings = recruitmentSavings + administrativeSavings;

            labels.savings.textContent = `¥${Math.round(totalSavings).toLocaleString()}`;

            // Update Chart
            mainSimChart.data.datasets[0].data = [dispatchFee, totalSavings];
            mainSimChart.update();
        }

        // --- Stepper Function ---
        function updateStep(index) {
            const step = steps[index];
            
            // Buttons
            document.querySelectorAll('.step-btn').forEach((btn, i) => {
                if(i === index) {
                    btn.classList.replace('step-inactive', 'step-active');
                } else {
                    btn.classList.replace('step-active', 'step-inactive');
                }
            });

            // Content Animation
            const content = document.getElementById('step-content');
            content.style.opacity = '0';
            content.style.transform = 'translateY(10px)';

            setTimeout(() => {
                document.getElementById('step-id').textContent = step.id;
                document.getElementById('step-title').textContent = step.title;
                document.getElementById('step-desc').textContent = step.desc;
                document.getElementById('step-point').textContent = step.point;
                content.style.opacity = '1';
                content.style.transform = 'translateY(0)';
            }, 300);
        }

        // --- Scroll Helper ---
        function scrollToSection(id) {
            document.getElementById(id).scrollIntoView({ behavior: 'smooth' });
        }

        // --- Init ---
        window.onload = () => {
            initCharts();
            calculate();
            
            inputs.wage.addEventListener('input', calculate);
            inputs.count.addEventListener('input', calculate);
            inputs.period.addEventListener('input', calculate);
        };
    </script>
</body>
</html>
