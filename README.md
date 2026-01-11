<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Unitize | White Paper V1.0</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Plus Jakarta Sans', sans-serif; scroll-behavior: smooth; }
        .prose h2 { margin-top: 2.5rem; margin-bottom: 1.25rem; font-size: 1.875rem; font-weight: 700; color: #0f172a; border-bottom: 2px solid #f1f5f9; padding-bottom: 0.5rem; }
        .prose h3 { margin-top: 1.5rem; margin-bottom: 0.75rem; font-size: 1.25rem; font-weight: 600; color: #10b981; }
        .prose p { margin-bottom: 1.25rem; line-height: 1.75; color: #475569; }
        .sidebar-link { transition: all 0.2s; }
        .sidebar-link:hover { color: #10b981; padding-left: 4px; }
    </style>
</head>
<body class="bg-slate-50">

    <nav class="sticky top-0 z-50 bg-white/80 backdrop-blur-md border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
            <a href="index.html" class="text-xl font-bold tracking-tighter flex items-center text-slate-900">
                <div class="w-7 h-7 bg-emerald-500 rounded mr-2 flex items-center justify-center text-white text-xs">U</div>
                Unitize <span class="ml-2 text-slate-400 font-medium text-sm">Docs</span>
            </a>
            <a href="index.html" class="text-sm font-semibold text-emerald-600 hover:text-emerald-700">← Back to Main Site</a>
        </div>
    </nav>

    <div class="max-w-7xl mx-auto px-6 py-12 grid lg:grid-cols-4 gap-12">
        
        <aside class="hidden lg:block">
            <div class="sticky top-24 space-y-4">
                <h4 class="text-xs font-bold uppercase tracking-widest text-slate-400">Table of Contents</h4>
                <nav class="flex flex-col space-y-3 text-sm font-medium text-slate-600">
                    <a href="#summary" class="sidebar-link">1. Executive Summary</a>
                    <a href="#problem" class="sidebar-link">2. The Problem</a>
                    <a href="#solution" class="sidebar-link">3. The Solution</a>
                    <a href="#technical" class="sidebar-link">4. Technical Infrastructure</a>
                    <a href="#founders" class="sidebar-link">5. Founders NFT Utility</a>
                    <a href="#tokenomics" class="sidebar-link">6. Transparency</a>
                    <a href="#legal" class="sidebar-link">7. Legal & Compliance</a>
                    <a href="#roadmap" class="sidebar-link">8. Roadmap</a>
                </nav>
            </div>
        </aside>

        <main class="lg:col-span-3 bg-white p-8 lg:p-16 rounded-3xl shadow-sm border border-slate-200 prose max-w-none">
            
            <header class="mb-12 border-b border-slate-100 pb-12">
                <span class="text-emerald-600 font-bold text-sm uppercase tracking-widest">Official Document</span>
                <h1 class="text-4xl lg:text-5xl font-extrabold text-slate-900 mt-4 mb-6 tracking-tight">Unitize White Paper V1.0</h1>
                <p class="text-slate-500 italic">Last Updated: January 2026</p>
            </header>

            <section id="summary">
                <h2>1. Executive Summary</h2>
                <p>Unitize is a decentralized real estate investment ecosystem designed to bridge the gap between liquid digital assets and illiquid physical property. By leveraging the <strong>Unitize Founders NFT</strong>, we allow investors to acquire fractional ownership of institutional-grade properties. Our mission is to democratize access to high-yield real estate, providing a transparent, automated, and secure pipeline for rental income distribution directly to a user’s digital wallet.</p>
            </section>

            <section id="problem">
                <h2>2. The Problem</h2>
                <p>Traditional real estate investment is plagued by three primary barriers: high capital requirements, extreme illiquidity, and administrative friction. Most premier properties are restricted to institutional funds, leaving the average investor with few options for passive, asset-backed income.</p>
            </section>

            <section id="solution">
                <h2>3. The Solution</h2>
                <p>Unitize "unitizes" physical assets into digital fractions. Each property is held by a dedicated Special Purpose Vehicle (SPV), and ownership is represented by NFTs. This allows for instant settlement, 24/7 liquidity, and automated dividend distribution.</p>
                
            </section>

            <section id="technical">
                <h2>4. Technical Infrastructure</h2>
                <h3>4.1 The Smart Contract Architecture</h3>
                <p>Unitize utilizes an Asset Vault Contract to store metadata and legal links. Our Distribution Engine calculates net profits (Gross Rent - Expenses) and triggers monthly claimable events for NFT holders.</p>
            </section>

            <section id="founders">
                <h2>5. Unitize Founders NFT Utility</h2>
                <p>The <strong>Unitize Founders</strong> NFT is the cornerstone of the ecosystem. Holders receive first access to new property drops and a share of the platform’s global performance fees.</p>
                <ul class="bg-slate-50 p-6 rounded-xl list-disc list-inside text-slate-600 space-y-2">
                    <li>Yield Multiplier: 5% bonus on rental yields.</li>
                    <li>Staking Rewards: Earn platform governance tokens.</li>
                    <li>Priority Minting: 48-hour early access.</li>
                </ul>
            </section>

            <section id="tokenomics">
                <h2>6. Transparency & Distribution</h2>
                <p>Every dollar collected in rent is accounted for on-chain. Before distribution, we ensure the property is fully protected through dedicated reserves.</p>
                
            </section>

            <section id="legal">
                <h2>7. Legal & Compliance</h2>
                <p>Unitize utilizes a Series LLC structure. Each property is its own legal entity, insulating it from the liabilities of other properties. All participants must undergo KYC/AML verification.</p>
            </section>

            <section id="roadmap">
                <h2>8. Roadmap 2026</h2>
                <div class="space-y-6 mt-8">
                    <div class="flex gap-4">
                        <div class="font-bold text-emerald-500">Q1</div>
                        <div>Launch of Unitize Genesis (Founders NFT Mint)</div>
                    </div>
                    <div class="flex gap-4">
                        <div class="font-bold text-slate-400">Q2</div>
                        <div>First Residential Property Drop (Miami, FL)</div>
                    </div>
                    <div class="flex gap-4">
                        <div class="font-bold text-slate-400">Q3</div>
                        <div>Secondary Market Launch</div>
                    </div>
                </div>
            </section>

        </main>
    </div>

    <footer class="bg-slate-900 text-white py-12 mt-24">
        <div class="max-w-7xl mx-auto px-6 text-center">
            <p class="text-slate-500 text-sm mb-4">© 2026 Unitize Platform. For informational purposes only.</p>
        </div>
    </footer>

</body>
</html>
