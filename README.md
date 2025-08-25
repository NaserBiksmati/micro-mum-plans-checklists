<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>5-Minute Micro-Mum Plans: All Routines</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            margin: 0;
            padding: 0;
            background-color: #F8F8FC;
            color: #2C2C2C;
        }
        .page-container {
            /* Responsive adjustments for screen viewing */
            width: 95%; /* Use percentage for fluid width */
            max-width: 210mm; /* Max width for larger screens, mimicking A4 */
            min-height: auto; /* Auto height for content flow */
            margin: 1.5rem auto; /* Responsive margin, centered */
            background-color: #ffffff;
            border: 1px solid #eee;
            border-radius: 12px;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
            padding: 1.5rem; /* Responsive padding */
            box-sizing: border-box;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        /* Print-specific styles (A4 dimensions) */
        @media print {
            body { background-color: #fff; }
            .page-container {
                width: 210mm;
                height: 297mm; /* Fixed height for A4 print */
                margin: 0;
                padding: 12mm;
                box-shadow: none;
                border: none;
                border-radius: 0;
                page-break-after: always;
            }
            .page-container:last-of-type {
                page-break-after: avoid;
            }
        }

        /* Checkbox styling (already large and tickable) */
        .custom-checkbox {
            appearance: none;
            -webkit-appearance: none;
            -moz-appearance: none;
            width: 32px;
            height: 32px;
            border: 2px solid #B400FE;
            border-radius: 6px;
            cursor: pointer;
            outline: none;
            display: inline-block;
            vertical-align: middle;
            position: relative;
            background-color: #ffffff;
            flex-shrink: 0;
        }
        .custom-checkbox:checked {
            background-color: #B400FE;
            border-color: #B400FE;
        }
        .custom-checkbox:checked::before {
            content: '✓';
            display: block;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            font-size: 20px;
            color: #ffffff;
            font-weight: bold;
        }
        .qr-placeholder {
            width: 80px;
            height: 80px;
            background-color: #E0E0E0;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.75rem;
            line-height: 1.2;
            text-align: center;
            border-radius: 6px;
            color: #666;
        }
        .accent-text {
            color: #B400FE;
        }
        .highlight-box {
            background-color: #F8F0FF;
            border-left: 4px solid #B400FE;
            padding: 1rem 1.25rem;
            border-radius: 8px;
        }
        .routine-item {
            padding: 0.75rem 0;
            border-top: 1px dashed #E0E0E0;
        }
        .routine-item:first-of-type {
            border-top: none;
        }
        .demo-link {
            display: inline-flex;
            align-items: center;
            background-color: #F0F0F0;
            padding: 4px 8px;
            border-radius: 4px;
            font-weight: 600;
            color: #555;
            transition: background-color 0.2s;
        }
        .demo-link:hover {
            background-color: #e5e5e5;
            color: #333;
        }
    </style>
</head>
<body>
    <!-- Nap-Time Reset Plan -->
    <div class="page-container">
        <!-- Header -->
        <div class="flex justify-start items-start mb-8">
            <h1 class="text-3xl sm:text-4xl md:text-5xl font-extrabold leading-tight text-gray-800">5-Minute Micro-Mum Plan<br><span class="accent-text">✨ Nap-Time Reset</span></h1>
        </div>

        <!-- Benefit & Rules -->
        <div class="highlight-box mb-8">
            <h3 class="text-lg font-bold text-gray-800 mb-1">Wins on the busiest days—no floor, no sweat, just progress.</h3>
            <p class="text-sm text-gray-700 mb-0.5"><strong>Equipment:</strong> None or loop band.</p>
            <p class="text-sm text-gray-700"><strong>Pain Rule:</strong> Stop or swap if pain &gt;3/10.</p>
        </div>

        <!-- Routine -->
        <div class="flex-grow mb-8 space-y-4">
            <h2 class="text-xl sm:text-2xl font-bold mb-4">Your 3-Move Reset</h2>
            
            <div class="flex items-start routine-item">
                <input type="checkbox" class="custom-checkbox mt-1 mr-4">
                <div>
                    <h3 class="text-lg sm:text-xl font-bold accent-text mb-1 inline-block">1. 360-Degree Breathing + Pelvic Floor Activation</h3>
                    <a href="[Your Demo Video Link]" target="_blank" class="demo-link ml-2">▶ Demo</a>
                    <p class="text-sm text-gray-700">60-90 seconds</p>
                    <ul class="list-disc list-inside text-xs sm:text-sm text-gray-600 mt-1 space-y-0.5">
                        <li>Stand/sit tall, hand on ribs & abdomen.</li>
                        <li>Inhale deeply, ribs expand.</li>
                        <li>Exhale slowly, draw navel to spine, lightly contract pelvic floor.</li>
                        <li>Continue 60–90 s. Slow down if light-headed.</li>
                    </ul>
                </div>
            </div>

            <div class="flex items-start routine-item">
                <input type="checkbox" class="custom-checkbox mt-1 mr-4">
                <div>
                    <h3 class="text-lg sm:text-xl font-bold accent-text mb-1 inline-block">2. Sit-to-Stand (Chair Squats)</h3>
                    <a href="[Your Demo Video Link]" target="_blank" class="demo-link ml-2">▶ Demo</a>
                    <p class="text-sm text-gray-700">60-90 seconds</p>
                    <ul class="list-disc list-inside text-xs sm:text-sm text-gray-600 mt-1 space-y-0.5">
                        <li>Sit on sturdy chair, feet hip-width.</li>
                        <li>Lean, engage core, exhale to stand.</li>
                        <li>Inhale, lower slowly, tap chair.</li>
                        <li>Keep chest lifted, knees over toes. Option: hold basket/baby.</li>
                    </ul>
                </div>
            </div>

            <div class="flex items-start routine-item">
                <input type="checkbox" class="custom-checkbox mt-1 mr-4">
                <div>
                    <h3 class="text-lg sm:text-xl font-bold accent-text mb-1 inline-block">3. Supported Heel Raises + Shoulder Retracts</h3>
                    <a href="[Your Demo Video Link]" target="_blank" class="demo-link ml-2">▶ Demo</a>
                    <p class="text-sm text-gray-700">60-90 seconds</p>
                    <ul class="list-disc list-inside text-xs sm:text-sm text-gray-600 mt-1 space-y-0.5">
                        <li>Stand behind chair/counter for balance.</li>
                        <li>Engage core, exhale to rise on balls of feet.</li>
                        <li>Lower heels, squeeze shoulder blades, shoulders down.</li>
                        <li>Continue 60–90 s. Keep spine neutral.</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- Progress Log CTA -->
        <div class="text-center mb-6 mt-auto">
            <div class="flex items-center justify-center space-x-4">
                <div class="qr-placeholder flex-shrink-0">
                    <span>Log QR<br>Simple Form</span>
                </div>
                <p class="text-lg font-bold text-gray-800">Tick each box. Scan to log in 10 seconds.</p>
            </div>
        </div>

        <!-- Footer -->
        <div class="text-center text-xs text-gray-500 mt-4">
            <p class="mb-1">If flare, use Flare-Up Fast Track.</p>
            <div class="mt-2 text-gray-400 font-medium">
                <span>[Your Logo]</span> &bull; <span>yourwebsite.com</span>
            </div>
        </div>
    </div>

    <!-- Park Bench Power-Up Plan -->
    <div class="page-container">
        <!-- Header -->
        <div class="flex justify-start items-start mb-8">
            <h1 class="text-3xl sm:text-4xl md:text-5xl font-extrabold leading-tight text-gray-800">5-Minute Micro-Mum Plan<br><span class="accent-text">🌳 Park Bench Power-Up</span></h1>
        </div>

        <!-- Benefit & Rules -->
        <div class="highlight-box mb-8">
            <h3 class="text-lg font-bold text-gray-800 mb-1">Perfect for park trips or outdoor errands. Use a bench or low step and stroller for support. Move slowly with good form and deep breaths.</h3>
            <p class="text-sm text-gray-700 mb-0.5"><strong>Equipment:</strong> Park bench or railing.</p>
            <p class="text-sm text-gray-700"><strong>Pain Rule:</strong> Stop or swap if pain &gt;3/10.</p>
        </div>

        <!-- Routine -->
        <div class="flex-grow mb-8 space-y-4">
            <h2 class="text-xl sm:text-2xl font-bold mb-4">Your 3-Move Reset</h2>
            
            <div class="flex items-start routine-item">
                <input type="checkbox" class="custom-checkbox mt-1 mr-4">
                <div>
                    <h3 class="text-lg sm:text-xl font-bold accent-text mb-1 inline-block">1. Incline Bench Push-Up</h3>
                    <a href="[Your Demo Video Link]" target="_blank" class="demo-link ml-2">▶ Demo</a>
                    <p class="text-sm text-gray-700">60-90 seconds</p>
                    <ul class="list-disc list-inside text-xs sm:text-sm text-gray-600 mt-1 space-y-0.5">
                        <li>Stand facing bench, hands shoulder-width.</li>
                        <li>Walk feet back, body straight line.</li>
                        <li>Inhale lower chest; exhale press up.</li>
                        <li>Core engaged, no sagging hips.</li>
                    </ul>
                </div>
            </div>

            <div class="flex items-start routine-item">
                <input type="checkbox" class="custom-checkbox mt-1 mr-4">
                <div>
                    <h3 class="text-lg sm:text-xl font-bold accent-text mb-1 inline-block">2. Step-Up or Bench Squat</h3>
                    <a href="[Your Demo Video Link]" target="_blank" class="demo-link ml-2">▶ Demo</a>
                    <p class="text-sm text-gray-700">60-90 seconds</p>
                    <ul class="list-disc list-inside text-xs sm:text-sm text-gray-600 mt-1 space-y-0.5">
                        <li>Face bench, stroller nearby.</li>
                        <li>Right foot on bench, step up. Tap left.</li>
                        <li>Step down with control. Switch legs.</li>
                        <li>Option: Squat if bench is high.</li>
                    </ul>
                </div>
            </div>

            <div class="flex items-start routine-item">
                <input type="checkbox" class="custom-checkbox mt-1 mr-4">
                <div>
                    <h3 class="text-lg sm:text-xl font-bold accent-text mb-1 inline-block">3. Stroller-Supported Hip Extensions</h3>
                    <a href="[Your Demo Video Link]" target="_blank" class="demo-link ml-2">▶ Demo</a>
                    <p class="text-sm text-gray-700">30-45 s per leg</p>
                    <ul class="list-disc list-inside text-xs sm:text-sm text-gray-600 mt-1 space-y-0.5">
                        <li>Stand upright, hold stroller for balance.</li>
                        <li>Engage core, extend one leg back.</li>
                        <li>Squeeze glutes, return to start.</li>
                        <li>Torso upright, hips square.</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- Progress Log CTA -->
        <div class="text-center mb-6 mt-auto">
            <div class="flex items-center justify-center space-x-4">
                <div class="qr-placeholder flex-shrink-0">
                    <span>Log QR<br>Simple Form</span>
                </div>
                <p class="text-lg font-bold text-gray-800">Tick each box. Scan to log in 10 seconds.</p>
            </div>
        </div>

        <!-- Footer -->
        <div class="text-center text-xs text-gray-500 mt-4">
            <p class="mb-1">If flare, use Flare-Up Fast Track.</p>
            <div class="mt-2 text-gray-400 font-medium">
                <span>[Your Logo]</span> &bull; <span>yourwebsite.com</span>
            </div>
        </div>
    </div>

    <!-- Bad-Sleep Day Save Plan -->
    <div class="page-container">
        <!-- Header -->
        <div class="flex justify-start items-start mb-8">
            <h1 class="text-3xl sm:text-4xl md:text-5xl font-extrabold leading-tight text-gray-800">5-Minute Micro-Mum Plan<br><span class="accent-text">🧘‍♀️ Bad-Sleep Day Save</span></h1>
        </div>

        <!-- Benefit & Rules -->
        <div class="highlight-box mb-8">
            <h3 class="text-lg font-bold text-gray-800 mb-1">For rough nights, gentle, standing movement boosts mood and eases tension. No equipment needed, even in pyjamas. Each lasts 60–90 seconds.</h3>
            <p class="text-sm text-gray-700 mb-0.5"><strong>Equipment:</strong> None.</p>
            <p class="text-sm text-gray-700"><strong>Pain Rule:</strong> Stop or swap if pain &gt;3/10.</p>
        </div>

        <!-- Routine -->
        <div class="flex-grow mb-8 space-y-4">
            <h2 class="text-xl sm:text-2xl font-bold mb-4">Your 3-Move Reset</h2>
            
            <div class="flex items-start routine-item">
                <input type="checkbox" class="custom-checkbox mt-1 mr-4">
                <div>
                    <h3 class="text-lg sm:text-xl font-bold accent-text mb-1 inline-block">1. Standing Cat-Cow Stretch</h3>
                    <a href="[Your Demo Video Link]" target="_blank" class="demo-link ml-2">▶ Demo</a>
                    <p class="text-sm text-gray-700">60-90 seconds</p>
                    <ul class="list-disc list-inside text-xs sm:text-sm text-gray-600 mt-1 space-y-0.5">
                        <li>Feet hip-width, knees bent.</li>
                        <li>Hands on thighs, inhale arch back (cow).</li>
                        <li>Exhale round spine, tuck chin (cat).</li>
                        <li>Slowly match breath to movement.</li>
                    </ul>
                </div>
            </div>

            <div class="flex items-start routine-item">
                <input type="checkbox" class="custom-checkbox mt-1 mr-4">
                <div>
                    <h3 class="text-lg sm:text-xl font-bold accent-text mb-1 inline-block">2. March-and-Reach</h3>
                    <a href="[Your Demo Video Link]" target="_blank" class="demo-link ml-2">▶ Demo</a>
                    <p class="text-sm text-gray-700">60-90 seconds</p>
                    <ul class="list-disc list-inside text-xs sm:text-sm text-gray-600 mt-1 space-y-0.5">
                        <li>Stand tall, gently march in place.</li>
                        <li>Lift knee, reach opposite arm overhead.</li>
                        <li>Switch sides, breathe naturally, shoulders relaxed.</li>
                    </ul>
                </div>
            </div>

            <div class="flex items-start routine-item">
                <input type="checkbox" class="custom-checkbox mt-1 mr-4">
                <div>
                    <h3 class="text-lg sm:text-xl font-bold accent-text mb-1 inline-block">3. Side-Body Stretch with Mini Back Bend</h3>
                    <a href="[Your Demo Video Link]" target="_blank" class="demo-link ml-2">▶ Demo</a>
                    <p class="text-sm text-gray-700">60-90 seconds</p>
                    <ul class="list-disc list-inside text-xs sm:text-sm text-gray-600 mt-1 space-y-0.5">
                        <li>Feet wider than hips.</li>
                        <li>Inhale, right arm overhead, lean left; exhale center.</li>
                        <li>Repeat other side. Clasp hands behind back, open chest.</li>
                        <li>Hold a few breaths.</li>
                    </ul>
                </div>
            </div>
        </div>

        <!-- Progress Log CTA -->
        <div class="text-center mb-6 mt-auto">
            <div class="flex items-center justify-center space-x-4">
                <div class="qr-placeholder flex-shrink-0">
                    <span>Log QR<br>Simple Form</span>
                </div>
                <p class="text-lg font-bold text-gray-800">Tick each box. Scan to log in 10 seconds.</p>
            </div>
        </div>

        <!-- Footer -->
        <div class="text-center text-xs text-gray-500 mt-4">
            <p class="mb-1">If flare, use Flare-Up Fast Track.</p>
            <div class="mt-2 text-gray-400 font-medium">
                <span>[Your Logo]</span> &bull; <span>yourwebsite.com</span>
            </div>
        </div>
    </div>
</body>
</html>
