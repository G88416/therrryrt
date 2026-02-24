<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Quantum Lotto Predictor Pro</title>
    <style>
        :root {
            --primary: #6a11cb;
            --secondary: #2575fc;
            --danger: #ff416c;
            --warning: #ff7b25;
            --success: #1dd1a1;
            --dark: #2d3436;
            --light: #f5f6fa;
        }
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            min-height: 100vh;
            color: var(--dark);
            line-height: 1.6;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }
        header {
            text-align: center;
            margin-bottom: 3rem;
            position: relative;
        }
        header::after {
            content: '';
            display: block;
            width: 100px;
            height: 4px;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            margin: 1rem auto;
            border-radius: 2px;
        }
        h1 {
            font-size: 2.5rem;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 0.5rem;
        }
        .subtitle {
            font-weight: 300;
            color: #666;
            font-size: 1.1rem;
        }
        .card {
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.1);
            padding: 2rem;
            margin-bottom: 2rem;
            transition: transform 0.3s, box-shadow 0.3s;
        }
        .card:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.15);
        }
        .card h2 {
            margin-bottom: 1.5rem;
            color: var(--dark);
            position: relative;
            padding-bottom: 0.5rem;
        }
        .card h2::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 50px;
            height: 3px;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            border-radius: 3px;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        .form-group {
            margin-bottom: 1.5rem;
        }
        label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 500;
            color: var(--dark);
        }
        input, select {
            width: 100%;
            padding: 0.8rem 1rem;
            border: 1px solid #ddd;
            border-radius: 8px;
            font-size: 1rem;
            transition: all 0.3s;
        }
        input:focus, select:focus {
            border-color: var(--primary);
            outline: none;
            box-shadow: 0 0 0 3px rgba(106, 17, 203, 0.2);
        }
        .btn {
            display: inline-block;
            padding: 0.8rem 1.5rem;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            color: white;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            font-weight: 500;
            cursor: pointer;
            transition: all 0.3s;
            text-align: center;
            text-decoration: none;
        }
        .btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        .btn-secondary {
            background: linear-gradient(to right, var(--success), #1abc9c);
        }
        .btn-danger {
            background: linear-gradient(to right, var(--danger), #ff4d4d);
        }
        .btn-warning {
            background: linear-gradient(to right, var(--warning), #ff9a44);
        }
        .number-ball {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 50px;
            height: 50px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            font-weight: bold;
            font-size: 1.2rem;
            margin: 0.5rem;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            transition: all 0.3s;
        }
        .number-ball:hover {
            transform: scale(1.1) rotate(10deg);
        }
        .powerball {
            background: linear-gradient(135deg, var(--danger), #ff4d4d);
        }
        .megaball {
            background: linear-gradient(135deg, var(--warning), #ff9a44);
        }
        .luckystar {
            background: linear-gradient(135deg, var(--success), #1abc9c);
        }
        .results {
            text-align: center;
            padding: 2rem;
            min-height: 200px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
        }
        .tab-container {
            margin-bottom: 2rem;
        }
        .tabs {
            display: flex;
            border-bottom: 1px solid #ddd;
            margin-bottom: 1.5rem;
        }
        .tab {
            padding: 0.8rem 1.5rem;
            cursor: pointer;
            border-bottom: 3px solid transparent;
            font-weight: 500;
            transition: all 0.3s;
        }
        .tab.active {
            border-bottom-color: var(--primary);
            color: var(--primary);
        }
        .tab-content {
            display: none;
            animation: fadeIn 0.5s ease-in-out;
        }
        .tab-content.active {
            display: block;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }
        .history-item {
            padding: 1rem;
            border-bottom: 1px solid #eee;
            transition: background-color 0.2s;
        }
        .history-item:hover {
            background-color: #f9f9f9;
        }
        .disclaimer {
            margin-top: 3rem;
            padding: 1.5rem;
            background-color: #fff3f3;
            border-left: 4px solid var(--danger);
            border-radius: 0 8px 8px 0;
            font-size: 0.9rem;
        }
        .algorithm-info {
            background-color: #f0f7ff;
            padding: 1rem;
            border-radius: 8px;
            margin-top: 1rem;
            font-size: 0.9rem;
            border-left: 4px solid var(--secondary);
        }
        .copy-seed {
            display: flex;
            margin-top: 1rem;
        }
        .copy-seed input {
            flex-grow: 1;
            border-top-right-radius: 0;
            border-bottom-right-radius: 0;
        }
        .copy-seed button {
            border-top-left-radius: 0;
            border-bottom-left-radius: 0;
            padding: 0 1rem;
        }
        .stats {
            display: flex;
            justify-content: space-between;
            margin-top: 1rem;
            font-size: 0.9rem;
            color: #666;
        }
        .visualization {
            height: 200px;
            background: #f9f9f9;
            border-radius: 8px;
            margin-top: 1rem;
            position: relative;
            overflow: hidden;
        }
        .visualization::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: linear-gradient(transparent, rgba(255,255,255,0.8));
        }
        .tooltip {
            position: absolute;
            background: rgba(0,0,0,0.7);
            color: white;
            padding: 0.5rem;
            border-radius: 4px;
            font-size: 0.8rem;
            pointer-events: none;
            opacity: 0;
            transition: opacity 0.3s;
            z-index: 10;
        }
        @media (max-width: 768px) {
            .container {
                padding: 1rem;
            }
            h1 {
                font-size: 2rem;
            }
            .grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
</head>
<body>
    <div class="container">
        <header>
            <h1>Quantum Lotto Predictor Pro</h1>
            <p class="subtitle">Advanced pseudo-random number analysis with multiple algorithms</p>
        </header>

        <div class="tab-container">
            <div class="tabs">
                <div class="tab active" onclick="switchTab('predict')">Number Generator</div>
                <div class="tab" onclick="switchTab('reverse')">Seed Reverse</div>
                <div class="tab" onclick="switchTab('history')">History</div>
                <div class="tab" onclick="switchTab('analysis')">Analysis</div>
            </div>
            
            <div id="predict" class="tab-content active">
                <div class="grid">
                    <div class="card">
                        <h2>Generator Configuration</h2>
                        <div class="form-group">
                            <label for="seed">Seed Number:</label>
                            <input type="number" id="seed" placeholder="Enter any number (e.g., 12345)">
                        </div>
                        <div class="form-group">
                            <label for="lotto-type">Lottery Type:</label>
                            <select id="lotto-type">
                                <option value="powerball">Powerball (5/69 + 1/26)</option>
                                <option value="megamillions">Mega Millions (5/70 + 1/25)</option>
                                <option value="euro">EuroMillions (5/50 + 2/12)</option>
                                <option value="6-49">6/49 (6/49)</option>
                                <option value="custom">Custom</option>
                            </select>
                        </div>
                        <div class="form-group" id="custom-settings" style="display: none;">
                            <label>Custom Settings:</label>
                            <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px;">
                                <input type="number" id="custom-main" placeholder="Main numbers" min="1">
                                <input type="number" id="custom-main-max" placeholder="Max main number">
                                <input type="number" id="custom-special" placeholder="Special numbers" min="0">
                                <input type="number" id="custom-special-max" placeholder="Max special number">
                            </div>
                        </div>
                        <div class="form-group">
                            <label for="algorithm">PRNG Algorithm:</label>
                            <select id="algorithm">
                                <option value="lcg">Linear Congruential (LCG)</option>
                                <option value="mt">Mersenne Twister</option>
                                <option value="xorshift">XORShift</option>
                                <option value="pcg">PCG Family</option>
                                <option value="xoroshiro">Xoroshiro128+</option>
                            </select>
                            <div class="algorithm-info" id="algorithm-info">
                                <strong>Linear Congruential Generator (LCG):</strong><br>
                                X<sub>n+1</sub> = (a × X<sub>n</sub> + c) mod m<br>
                                Fast and simple, but predictable with enough outputs.
                            </div>
                        </div>
                        <button class="btn" onclick="generateNumbers()">Generate Numbers</button>
                        <button class="btn btn-warning" onclick="randomSeed()">Random Seed</button>
                    </div>
                    
                    <div class="card">
                        <h2>Prediction Results</h2>
                        <div class="results" id="predicted-numbers">
                            <p style="color: #999;">Your generated numbers will appear here</p>
                        </div>
                        <div class="stats">
                            <div id="generation-time"></div>
                            <div id="sequence-info"></div>
                        </div>
                        <div class="copy-seed">
                            <input type="text" id="seed-output" readonly placeholder="Current seed will appear here">
                            <button class="btn" onclick="copySeed()">Copy</button>
                        </div>
                        <div class="visualization" id="visualization">
                            <div class="tooltip" id="visual-tooltip"></div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div id="reverse" class="tab-content">
                <div class="grid">
                    <div class="card">
                        <h2>Seed Reverse Engineering</h2>
                        <p>Attempt to find the original seed from observed numbers (works best with LCG algorithm)</p>
                        
                        <div class="form-group">
                            <label for="observed-numbers">Observed Numbers (comma separated):</label>
                            <input type="text" id="observed-numbers" placeholder="e.g., 17, 42, 8, 35, 19">
                        </div>
                        <div class="form-group">
                            <label for="reverse-algorithm">PRNG Algorithm:</label>
                            <select id="reverse-algorithm">
                                <option value="lcg">Linear Congruential (LCG)</option>
                                <option value="xorshift">XORShift</option>
                                <option value="mt">Mersenne Twister</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="search-range">Search Range:</label>
                            <select id="search-range">
                                <option value="1000">Small (1-1,000)</option>
                                <option value="10000">Medium (1-10,000)</option>
                                <option value="100000">Large (1-100,000)</option>
                                <option value="1000000">Very Large (1-1,000,000)</option>
                                <option value="custom">Custom Range</option>
                            </select>
                            <div id="custom-range" style="display: none; margin-top: 10px;">
                                <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 10px;">
                                    <input type="number" id="range-start" placeholder="Start">
                                    <input type="number" id="range-end" placeholder="End">
                                </div>
                            </div>
                        </div>
                        <button class="btn btn-secondary" onclick="reverseSeed()">Find Seed</button>
                        
                        <div id="reverse-results" style="margin-top: 20px; display: none;">
                            <h3>Possible Seeds</h3>
                            <div id="seed-candidates"></div>
                            <p id="reverse-stats"></p>
                        </div>
                    </div>
                    
                    <div class="card">
                        <h2>Reverse Engineering Analysis</h2>
                        <div id="reverse-analysis">
                            <p>Enter observed numbers to analyze possible seeds.</p>
                            <div class="algorithm-info">
                                <strong>Note:</strong> Reverse engineering works best with:<br>
                                - Simple PRNGs like LCG<br>
                                - At least 3-4 consecutive numbers<br>
                                - Limited search ranges for performance
                            </div>
                        </div>
                        <div class="visualization" id="reverse-visualization">
                            <div class="tooltip" id="reverse-tooltip"></div>
                        </div>
                    </div>
                </div>
            </div>
            
            <div id="history" class="tab-content">
                <div class="card">
                    <h2>Generation History</h2>
                    <div id="history-list"></div>
                    <button class="btn btn-danger" onclick="clearHistory()" style="margin-top: 1rem;">Clear History</button>
                </div>
            </div>
            
            <div id="analysis" class="tab-content">
                <div class="grid">
                    <div class="card">
                        <h2>Algorithm Analysis</h2>
                        <div class="form-group">
                            <label for="analysis-algorithm">Select Algorithm:</label>
                            <select id="analysis-algorithm">
                                <option value="lcg">Linear Congruential (LCG)</option>
                                <option value="mt">Mersenne Twister</option>
                                <option value="xorshift">XORShift</option>
                            </select>
                        </div>
                        <button class="btn" onclick="runAnalysis()">Run Analysis</button>
                        <div id="analysis-results" style="margin-top: 1rem;"></div>
                    </div>
                    
                    <div class="card">
                        <h2>Visualization</h2>
                        <div class="visualization" id="algorithm-visualization"></div>
                        <div id="algorithm-stats" style="margin-top: 1rem;"></div>
                    </div>
                </div>
            </div>
        </div>
        
        <div class="disclaimer">
            <strong>Important Legal Disclaimer:</strong> This tool is for educational and research purposes only. It demonstrates pseudo-random number generation concepts and should not be used for actual lottery prediction. Real lottery systems use cryptographically secure random number generation that cannot be predicted using these methods. Gambling may be illegal in some jurisdictions and can be addictive. Please use responsibly.
        </div>
    </div>

    <script>
        // Enhanced PRNG Algorithms
        const PRNG = {
            // Linear Congruential Generator
            lcg: function(seed) {
                const a = 1664525;
                const c = 1013904223;
                const m = Math.pow(2, 32);
                seed = (a * seed + c) % m;
                return { value: seed / m, nextSeed: seed };
            },
            
            // Mersenne Twister (simplified implementation)
            mt: function(seed) {
                const N = 624;
                const M = 397;
                const MATRIX_A = 0x9908b0df;
                const UPPER_MASK = 0x80000000;
                const LOWER_MASK = 0x7fffffff;
                
                if (this.mt === undefined) {
                    this.mt = new Array(N);
                    this.index = N;
                }
                
                if (this.index >= N) {
                    if (this.index === N) {
                        this.mt[0] = seed >>> 0;
                        for (this.index = 1; this.index < N; this.index++) {
                            this.mt[this.index] = (1812433253 * (this.mt[this.index-1] ^ (this.mt[this.index-1] >>> 30)) + this.index;
                            this.mt[this.index] >>>= 0;
                        }
                    }
                    
                    for (let i = 0; i < N; i++) {
                        const y = (this.mt[i] & UPPER_MASK) | (this.mt[(i+1) % N] & LOWER_MASK);
                        this.mt[i] = this.mt[(i + M) % N] ^ (y >>> 1) ^ ((y & 1) ? MATRIX_A : 0);
                    }
                    this.index = 0;
                }
                
                let y = this.mt[this.index++];
                y ^= (y >>> 11);
                y ^= ((y << 7) & 0x9d2c5680);
                y ^= ((y << 15) & 0xefc60000);
                y ^= (y >>> 18);
                
                return { value: (y >>> 0) / 4294967296, nextSeed: seed };
            },
            
            // XORShift128+
            xoroshiro: function(seed) {
                if (this.s === undefined) {
                    this.s = [seed, seed ^ 0x6c078965];
                }
                
                let s0 = this.s[0];
                let s1 = this.s[1];
                const result = (s0 + s1) >>> 0;
                
                s1 ^= s0;
                this.s[0] = ((s0 << 24) | (s0 >>> 8)) ^ s1 ^ (s1 << 16);
                this.s[1] = (s1 << 11) | (s1 >>> 21);
                
                return { value: result / 4294967296, nextSeed: seed };
            },
            
            // PCG Family
            pcg: function(seed) {
                if (this.state === undefined) {
                    this.state = seed;
                    this.inc = 1;
                }
                
                const oldstate = this.state;
                this.state = oldstate * 6364136223846793005 + this.inc;
                const xorshifted = ((oldstate >>> 18) ^ oldstate) >>> 27;
                const rot = oldstate >>> 59;
                const value = (xorshifted >>> rot) | (xorshifted << ((-rot) & 31));
                
                return { value: value / 4294967296, nextSeed: seed };
            },
            
            // XORShift
            xorshift: function(seed) {
                seed ^= seed << 13;
                seed ^= seed >>> 17;
                seed ^= seed << 5;
                seed = seed >>> 0; // Ensure unsigned
                return { value: seed / 4294967296, nextSeed: seed };
            }
        };

        // Store generation history in localStorage
        let generationHistory = JSON.parse(localStorage.getItem('lottoHistory')) || [];
        
        // Initialize UI
        document.addEventListener('DOMContentLoaded', function() {
            updateHistoryDisplay();
            document.getElementById('lotto-type').addEventListener('change', updateCustomSettings);
            document.getElementById('algorithm').addEventListener('change', updateAlgorithmInfo);
            document.getElementById('search-range').addEventListener('change', updateRangeSettings);
            
            // Set default seed to current timestamp
            document.getElementById('seed').value = Math.floor(Date.now() / 1000);
        });
        
        function switchTab(tabId) {
            // Hide all tabs
            document.querySelectorAll('.tab-content').forEach(tab => {
                tab.classList.remove('active');
            });
            document.querySelectorAll('.tab').forEach(tab => {
                tab.classList.remove('active');
            });
            
            // Show selected tab
            document.getElementById(tabId).classList.add('active');
            document.querySelector(`.tab[onclick="switchTab('${tabId}')"]`).classList.add('active');
            
            // Special initialization for certain tabs
            if (tabId === 'analysis') {
                initAlgorithmAnalysis();
            }
        }
        
        function updateCustomSettings() {
            const lottoType = document.getElementById('lotto-type').value;
            const customSettings = document.getElementById('custom-settings');
            
            if (lottoType === 'custom') {
                customSettings.style.display = 'block';
            } else {
                customSettings.style.display = 'none';
            }
        }
        
        function updateRangeSettings() {
            const rangeType = document.getElementById('search-range').value;
            const customRange = document.getElementById('custom-range');
            
            if (rangeType === 'custom') {
                customRange.style.display = 'block';
            } else {
                customRange.style.display = 'none';
            }
        }
        
        function updateAlgorithmInfo() {
            const algorithm = document.getElementById('algorithm').value;
            const infoDiv = document.getElementById('algorithm-info');
            
            switch(algorithm) {
                case 'lcg':
                    infoDiv.innerHTML = `
                        <strong>Linear Congruential Generator (LCG):</strong><br>
                        X<sub>n+1</sub> = (a × X<sub>n</sub> + c) mod m<br>
                        Fast and simple, but predictable with enough outputs.
                    `;
                    break;
                case 'mt':
                    infoDiv.innerHTML = `
                        <strong>Mersenne Twister (MT19937):</strong><br>
                        623-dimensional equidistributed uniform pseudorandom number generator.<br>
                        Period of 2<sup>19937</sup>-1, widely used but not cryptographically secure.
                    `;
                    break;
                case 'xoroshiro':
                    infoDiv.innerHTML = `
                        <strong>Xoroshiro128+:</strong><br>
                        One of the fastest generators passing statistical tests.<br>
                        Period of 2<sup>128</sup>-1, used in many modern applications.
                    `;
                    break;
                case 'pcg':
                    infoDiv.innerHTML = `
                        <strong>PCG Family:</strong><br>
                        Permuted congruential generator with excellent statistical properties.<br>
                        Combines LCG with output permutation for better results.
                    `;
                    break;
                case 'xorshift':
                    infoDiv.innerHTML = `
                        <strong>XORShift:</strong><br>
                        Uses bitwise XOR and shifts to generate numbers.<br>
                        Very fast and has good statistical properties.
                    `;
                    break;
            }
        }
        
        function generateNumbers() {
            const startTime = performance.now();
            const seedInput = document.getElementById('seed').value;
            const lottoType = document.getElementById('lotto-type').value;
            const algorithm = document.getElementById('algorithm').value;
            
            if (!seedInput) {
                alert('Please enter a seed number');
                return;
            }
            
            let seed = parseInt(seedInput);
            const resultsDiv = document.getElementById('predicted-numbers');
            resultsDiv.innerHTML = '';
            
            let mainNumbers = [];
            let specialNumbers = [];
            let maxMain, maxSpecial, countMain, countSpecial;
            
            // Set parameters based on lottery type
            switch(lottoType) {
                case 'powerball':
                    maxMain = 69;
                    maxSpecial = 26;
                    countMain = 5;
                    countSpecial = 1;
                    break;
                case 'megamillions':
                    maxMain = 70;
                    maxSpecial = 25;
                    countMain = 5;
                    countSpecial = 1;
                    break;
                case 'euro':
                    maxMain = 50;
                    maxSpecial = 12;
                    countMain = 5;
                    countSpecial = 2;
                    break;
                case '6-49':
                    maxMain = 49;
                    maxSpecial = 0;
                    countMain = 6;
                    countSpecial = 0;
                    break;
                case 'custom':
                    maxMain = parseInt(document.getElementById('custom-main-max').value) || 49;
                    maxSpecial = parseInt(document.getElementById('custom-special-max').value) || 0;
                    countMain = parseInt(document.getElementById('custom-main').value) || 6;
                    countSpecial = parseInt(document.getElementById('custom-special').value) || 0;
                    break;
            }
            
            // Generate main numbers
            while(mainNumbers.length < countMain) {
                const result = PRNG[algorithm](seed);
                seed = result.nextSeed;
                const num = Math.floor(result.value * maxMain) + 1;
                if (!mainNumbers.includes(num)) {
                    mainNumbers.push(num);
                }
            }
            
            // Generate special numbers
            while(specialNumbers.length < countSpecial) {
                const result = PRNG[algorithm](seed);
                seed = result.nextSeed;
                const num = Math.floor(result.value * maxSpecial) + 1;
                if (!specialNumbers.includes(num)) {
                    specialNumbers.push(num);
                }
            }
            
            // Sort numbers
            mainNumbers.sort((a, b) => a - b);
            specialNumbers.sort((a, b) => a - b);
            
            // Display main numbers
            mainNumbers.forEach(num => {
                const ball = document.createElement('div');
                ball.className = 'number-ball';
                ball.textContent = num;
                resultsDiv.appendChild(ball);
            });
            
            // Display special numbers with appropriate class
            specialNumbers.forEach(num => {
                const ball = document.createElement('div');
                if (lottoType === 'powerball') {
                    ball.className = 'number-ball powerball';
                } else if (lottoType === 'megamillions') {
                    ball.className = 'number-ball megaball';
                } else if (lottoType === 'euro') {
                    ball.className = 'number-ball luckystar';
                } else {
                    ball.className = 'number-ball';
                }
                ball.textContent = num;
                resultsDiv.appendChild(ball);
            });
            
            // Update seed output
            document.getElementById('seed-output').value = seed;
            
            // Add to history
            const timestamp = new Date().toLocaleString();
            generationHistory.unshift({
                seed: seedInput,
                type: lottoType,
                algorithm,
                mainNumbers,
                specialNumbers,
                timestamp
            });
            
            // Keep only last 50 entries
            if (generationHistory.length > 50) {
                generationHistory = generationHistory.slice(0, 50);
            }
            
            localStorage.setItem('lottoHistory', JSON.stringify(generationHistory));
            updateHistoryDisplay();
            
            // Update stats
            const endTime = performance.now();
            document.getElementById('generation-time').textContent = `Generated in ${(endTime - startTime).toFixed(2)}ms`;
            document.getElementById('sequence-info').textContent = `Algorithm: ${algorithm.toUpperCase()}`;
            
            // Update visualization
            updateVisualization(mainNumbers, specialNumbers);
        }
        
        function randomSeed() {
            const randomSeed = Math.floor(Math.random() * 1000000);
            document.getElementById('seed').value = randomSeed;
        }
        
        function copySeed() {
            const seedOutput = document.getElementById('seed-output');
            seedOutput.select();
            document.execCommand('copy');
            alert('Seed copied to clipboard!');
        }
        
        function updateHistoryDisplay() {
            const historyList = document.getElementById('history-list');
            historyList.innerHTML = '';
            
            if (generationHistory.length === 0) {
                historyList.innerHTML = '<p>No generation history yet.</p>';
                return;
            }
            
            generationHistory.forEach((item, index) => {
                const historyItem = document.createElement('div');
                historyItem.className = 'history-item';
                
                let typeName = '';
                switch(item.type) {
                    case 'powerball': typeName = 'Powerball'; break;
                    case 'megamillions': typeName = 'Mega Millions'; break;
                    case 'euro': typeName = 'EuroMillions'; break;
                    case '6-49': typeName = '6/49'; break;
                    default: typeName = 'Custom';
                }
                
                historyItem.innerHTML = `
                    <strong>#${index + 1}:</strong> ${typeName} - ${item.algorithm.toUpperCase()}<br>
                    Seed: ${item.seed}<br>
                    Numbers: ${item.mainNumbers.join(', ')} 
                    ${item.specialNumbers.length ? '+ ' + item.specialNumbers.join(', ') : ''}<br>
                    <small>${item.timestamp}</small>
                `;
                
                historyList.appendChild(historyItem);
            });
        }
        
        function clearHistory() {
            if (confirm('Are you sure you want to clear all history?')) {
                generationHistory = [];
                localStorage.setItem('lottoHistory', JSON.stringify(generationHistory));
                updateHistoryDisplay();
            }
        }
        
        function reverseSeed() {
            const observedInput = document.getElementById('observed-numbers').value;
            const algorithm = document.getElementById('reverse-algorithm').value;
            const rangeType = document.getElementById('search-range').value;
            
            if (!observedInput) {
                alert('Please enter observed numbers');
                return;
            }
            
            const observedNumbers = observedInput.split(',').map(num => parseInt(num.trim()));
            let startRange, endRange;
            
            if (rangeType === 'custom') {
                startRange = parseInt(document.getElementById('range-start').value) || 0;
                endRange = parseInt(document.getElementById('range-end').value) || 1000000;
            } else {
                startRange = 1;
                endRange = parseInt(rangeType);
            }
            
            const candidates = [];
            const startTime = performance.now();
            
            // Brute-force search (optimized for demo)
            for (let guess = startRange; guess <= endRange; guess++) {
                let current = guess;
                let match = true;
                let generated = [];
                
                // Generate same number of values as observed
                for (let i = 0; i < observedNumbers.length; i++) {
                    const result = PRNG[algorithm](current);
                    current = result.nextSeed;
                    generated.push(result.value);
                }
                
                // Scale generated numbers to match observed range
                const maxObserved = Math.max(...observedNumbers);
                generated = generated.map(val => Math.floor(val * maxObserved) + 1);
                
                // Check if they match
                for (let i = 0; i < observedNumbers.length; i++) {
                    if (generated[i] !== observedNumbers[i]) {
                        match = false;
                        break;
                    }
                }
                
                if (match) {
                    candidates.push(guess);
                    if (candidates.length >= 5) break; // Limit to 5 candidates for demo
                }
                
                // Add small delay to prevent UI freeze
                if (guess % 1000 === 0) {
                    setTimeout(() => {}, 0);
                }
            }
            
            const endTime = performance.now();
            const resultsDiv = document.getElementById('reverse-results');
            const candidatesDiv = document.getElementById('seed-candidates');
            const statsDiv = document.getElementById('reverse-stats');
            
            candidatesDiv.innerHTML = '';
            
            if (candidates.length > 0) {
                candidatesDiv.innerHTML = '<p>Possible seeds that generate your sequence:</p>';
                candidates.forEach(seed => {
                    const seedItem = document.createElement('div');
                    seedItem.textContent = seed;
                    candidatesDiv.appendChild(seedItem);
                });
                
                statsDiv.textContent = `Found ${candidates.length} possible seeds in ${(endTime - startTime).toFixed(2)}ms (searched ${endRange - startRange + 1} possibilities)`;
            } else {
                candidatesDiv.innerHTML = '<p>No matching seeds found in the specified range.</p>';
                statsDiv.textContent = `Searched ${endRange - startRange + 1} possibilities in ${(endTime - startTime).toFixed(2)}ms`;
            }
            
            resultsDiv.style.display = 'block';
        }
        
        function updateVisualization(mainNumbers, specialNumbers) {
            const visualization = document.getElementById('visualization');
            visualization.innerHTML = '';
            
            // Create a simple bar chart visualization
            const allNumbers = [...mainNumbers, ...specialNumbers];
            const maxNumber = Math.max(...allNumbers);
            const height = visualization.clientHeight;
            const width = visualization.clientWidth;
            const barWidth = width / allNumbers.length;
            
            allNumbers.forEach((num, i) => {
                const barHeight = (num / maxNumber) * height;
                const bar = document.createElement('div');
                bar.style.position = 'absolute';
                bar.style.bottom = '0';
                bar.style.left = `${i * barWidth}px`;
                bar.style.width = `${barWidth - 2}px`;
                bar.style.height = `${barHeight}px`;
                bar.style.backgroundColor = i < mainNumbers.length ? 'rgba(106, 17, 203, 0.7)' : 'rgba(
