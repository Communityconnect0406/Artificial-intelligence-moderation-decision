










<html lang="en">
<head>
<meta charset="UTF-8">
<title>Ultra Advanced Discord Punishment Engine</title>
<style>
    :root {
        --bg: #05060a;
        --card: rgba(15, 17, 25, 0.9);
        --accent: #5865F2;
        --accent-soft: rgba(88, 101, 242, 0.25);
        --danger: #ed4245;
        --text-main: #ffffff;
        --text-soft: #a9b1c6;
        --border-subtle: rgba(255,255,255,0.06);
        --good: #3ba55d;
        --warn: #faa81a;
    }
    * { box-sizing: border-box; }
    body {
        margin: 0;
        height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        background: radial-gradient(circle at top, #1a1b26 0, #05060a 55%);
        font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
        color: var(--text-main);
    }
    .shell {
        width: 100%;
        max-width: 1200px;
        padding: 20px;
    }
    .title {
        font-size: 22px;
        font-weight: 700;
        margin-bottom: 6px;
        letter-spacing: 0.03em;
    }
    .subtitle {
        font-size: 13px;
        color: var(--text-soft);
        margin-bottom: 18px;
    }
    .grid {
        display: grid;
        grid-template-columns: 1.1fr 0.9fr;
        gap: 18px;
    }
    .card {
        background: var(--card);
        border-radius: 16px;
        padding: 18px 18px 16px;
        border: 1px solid var(--border-subtle);
        box-shadow: 0 18px 40px rgba(0,0,0,0.55);
        backdrop-filter: blur(18px);
    }
    .card-header {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 10px;
    }
    .card-title {
        font-size: 14px;
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 0.08em;
        color: var(--text-soft);
    }
    .pill {
        font-size: 11px;
        padding: 3px 8px;
        border-radius: 999px;
        background: var(--accent-soft);
        color: #cdd4ff;
    }
    label {
        display: block;
        font-size: 12px;
        margin-top: 10px;
        margin-bottom: 4px;
        color: var(--text-soft);
    }
    input, textarea, select {
        width: 100%;
        padding: 9px 10px;
        border-radius: 10px;
        border: 1px solid var(--border-subtle);
        background: rgba(10, 11, 18, 0.9);
        color: var(--text-main);
        font-size: 13px;
        outline: none;
        transition: border 0.15s, box-shadow 0.15s, background 0.15s;
    }
    input:focus, textarea:focus, select:focus {
        border-color: var(--accent);
        box-shadow: 0 0 0 1px rgba(88,101,242,0.6);
        background: rgba(10, 11, 18, 1);
    }
    textarea {
        resize: vertical;
        min-height: 90px;
        max-height: 220px;
    }
    .row {
        display: flex;
        gap: 10px;
    }
    .row > div { flex: 1; }

    .slider-row {
        display: flex;
        align-items: center;
        gap: 8px;
        margin-top: 4px;
    }
    .slider-row input[type="range"] {
        flex: 1;
        accent-color: var(--accent);
    }
    .slider-value {
        font-size: 11px;
        color: var(--text-soft);
        min-width: 40px;
        text-align: right;
    }

    button {
        margin-top: 14px;
        width: 100%;
        padding: 10px;
        border-radius: 999px;
        border: none;
        background: linear-gradient(135deg, #5865F2, #3c45b5);
        color: white;
        font-weight: 600;
        font-size: 13px;
        cursor: pointer;
        letter-spacing: 0.04em;
        text-transform: uppercase;
        box-shadow: 0 10px 25px rgba(88,101,242,0.55);
        transition: transform 0.08s ease-out, box-shadow 0.08s ease-out, filter 0.08s;
    }
    button:hover {
        transform: translateY(-1px);
        box-shadow: 0 14px 32px rgba(88,101,242,0.7);
        filter: brightness(1.05);
    }
    button:active {
        transform: translateY(0);
        box-shadow: 0 8px 18px rgba(88,101,242,0.5);
        filter: brightness(0.98);
    }

    .badge {
        display: inline-flex;
        align-items: center;
        gap: 6px;
        font-size: 11px;
        padding: 3px 8px;
        border-radius: 999px;
        background: rgba(255,255,255,0.04);
        color: var(--text-soft);
        margin-right: 6px;
        margin-top: 4px;
    }
    .badge-dot {
        width: 7px;
        height: 7px;
        border-radius: 999px;
        background: var(--accent);
    }

    .metric-row {
        display: grid;
        grid-template-columns: repeat(3, 1fr);
        gap: 10px;
        margin-top: 8px;
    }
    .metric {
        font-size: 11px;
        color: var(--text-soft);
    }
    .metric-label {
        display: flex;
        justify-content: space-between;
        margin-bottom: 3px;
    }
    .bar {
        width: 100%;
        height: 7px;
        border-radius: 999px;
        background: rgba(255,255,255,0.06);
        overflow: hidden;
    }
    .bar-fill {
        height: 100%;
        border-radius: 999px;
        background: linear-gradient(90deg, #3c45b5, #5865F2);
        width: 0%;
        transition: width 0.18s ease-out;
    }

    .result-main {
        font-size: 15px;
        font-weight: 600;
        margin-top: 8px;
    }
    .result-main span {
        padding: 2px 8px;
        border-radius: 999px;
        background: rgba(255,255,255,0.06);
    }
    .result-sub {
        font-size: 12px;
        color: var(--text-soft);
        margin-top: 4px;
    }
    .explanation {
        font-size: 12px;
        margin-top: 10px;
        padding: 8px 10px;
        border-radius: 10px;
        background: rgba(255,255,255,0.03);
        border: 1px solid rgba(255,255,255,0.05);
    }

    .category-list {
        margin-top: 10px;
        font-size: 11px;
        color: var(--text-soft);
    }
    .category-item {
        display: flex;
        justify-content: space-between;
        margin-top: 2px;
    }
    .category-name {
        opacity: 0.9;
    }
    .category-score {
        opacity: 0.8;
    }

    .status-line {
        margin-top: 10px;
        font-size: 11px;
        color: var(--text-soft);
        display: flex;
        justify-content: space-between;
        align-items: center;
    }
    .status-left {
        display: flex;
        align-items: center;
        gap: 4px;
    }
    .status-dot {
        width: 8px;
        height: 8px;
        border-radius: 999px;
        background: var(--good);
    }

    .reasoning {
        margin-top: 8px;
        font-size: 11px;
        color: var(--text-soft);
    }
    .reasoning ul {
        margin: 4px 0 0;
        padding-left: 16px;
    }
    .reasoning li {
        margin-top: 2px;
    }

    .ladder {
        margin-top: 10px;
        font-size: 11px;
        color: var(--text-soft);
    }
    .ladder span {
        padding: 2px 6px;
        border-radius: 999px;
        background: rgba(255,255,255,0.04);
        margin-right: 4px;
    }

    .case-id {
        font-size: 11px;
        color: var(--text-soft);
        margin-top: 6px;
    }

    @media (max-width: 950px) {
        .grid {
            grid-template-columns: 1fr;
        }
    }
</style>
</head>
<body>
<div class="shell">
    <div class="title">Ultra Advanced Discord Punishment Engine</div>
    <div class="subtitle">
        Heuristic moderation console with severity, confidence, strictness profiles, and a full reasoning breakdown.
    </div>

    <div class="grid">
        <!-- INPUT / CONTROL PANEL -->
        <div class="card">
            <div class="card-header">
                <div class="card-title">Case input</div>
                <div class="pill">Client-side · Heuristic Matrix v2.0</div>
            </div>

            <div class="row">
                <div>
                    <label>Discord Username</label>
                    <input id="username" placeholder="e.g. AVG#0001">
                </div>
                <div>
                    <label>Discord ID</label>
                    <input id="userid" placeholder="e.g. 123456789012345678">
                </div>
            </div>

            <label>Incident description</label>
            <textarea id="incident" placeholder="Paste logs or describe what happened in detail..."></textarea>

            <label>Past issues (approximate)</label>
            <div class="slider-row">
                <input id="history" type="range" min="0" max="6" value="0">
                <div class="slider-value"><span id="historyLabel">0</span> strikes</div>
            </div>

            <label>Strictness profile</label>
            <select id="strictProfile">
                <option value="lenient">Lenient (community-first, more warnings)</option>
                <option value="normal" selected>Normal (balanced)</option>
                <option value="strict">Strict (low tolerance)</option>
                <option value="zero">Zero-tolerance (max escalation)</option>
            </select>

            <label>Context weight (fine-tune strictness)</label>
            <div class="slider-row">
                <input id="strictness" type="range" min="0" max="100" value="50">
                <div class="slider-value"><span id="strictnessLabel">50</span>%</div>
            </div>

            <button id="runBtn">Analyse & Send to Webhook</button>

            <div class="status-line">
                <div class="status-left">
                    <div class="status-dot" id="statusDot"></div>
                    <span id="statusText">Ready to analyse.</span>
                </div>
                <span id="webhookStatus">Webhook: queued on decision</span>
            </div>
        </div>

        <!-- OUTPUT / PREVIEW PANEL -->
        <div class="card">
            <div class="card-header">
                <div class="card-title">Decision preview</div>
                <div>
                    <span class="badge">
                        <span class="badge-dot"></span>
                        Heuristic · Multi-category
                    </span>
                    <span class="badge">
                        Severity model v2.0
                    </span>
                </div>
            </div>

            <div class="metric-row">
                <div class="metric">
                    <div class="metric-label">
                        <span>Raw Severity</span>
                        <span id="rawSeverityLabel">0</span>
                    </div>
                    <div class="bar"><div id="rawSeverityBar" class="bar-fill"></div></div>
                </div>
                <div class="metric">
                    <div class="metric-label">
                        <span>Adjusted Severity</span>
                        <span id="adjSeverityLabel">0</span>
                    </div>
                    <div class="bar"><div id="adjSeverityBar" class="bar-fill"></div></div>
                </div>
                <div class="metric">
                    <div class="metric-label">
                        <span>Confidence</span>
                        <span id="confidenceLabel">0%</span>
                    </div>
                    <div class="bar"><div id="confidenceBar" class="bar-fill"></div></div>
                </div>
            </div>

            <div class="result-main">
                Punishment: <span id="punishmentLabel">–</span>
            </div>
            <div class="result-sub">
                Primary category: <span id="categoryLabel">–</span> · Secondary: <span id="secondaryLabel">–</span>
            </div>

            <div class="explanation" id="explanationBox">
                Explanation will appear here in exactly two sentences once you run the engine.
            </div>

            <div class="reasoning" id="reasoningBox">
                <strong>Reasoning summary:</strong>
                <ul id="reasoningList">
                    <li>No analysis yet.</li>
                </ul>
            </div>

            <div class="category-list" id="categoryList">
                <div class="category-item">
                    <span class="category-name">No analysis yet.</span>
                    <span class="category-score"></span>
                </div>
            </div>

            <div class="ladder" id="ladderBox">
                <strong>Escalation ladder:</strong>
                <span id="ladderDown">–</span>
                <span id="ladderCurrent">–</span>
                <span id="ladderUp">–</span>
            </div>

            <div class="case-id" id="caseIdBox">
                Case fingerprint: –
            </div>
        </div>
    </div>
</div>

<script>
const WEBHOOK_URL = "https://discord.com/api/webhooks/1487982199885135945/3km5hcfQJ5H5dxInPkGcYA77XTWbanxfUBO_OawtF5GfmkTKd2qL0eDHCLewdQ_4SqfG";

const CATEGORY_CONFIG = [
    {
        key: "threat",
        label: "Threats / Doxxing / Extreme Harm",
        weight: 1.0,
        keywords: ["threat", "kill", "dox", "doxx", "swat", "bomb", "shoot", "stab", "suicide bait", "kys", "self harm"],
        baseSeverity: 85
    },
    {
        key: "hate",
        label: "Hate / Slurs / Discrimination",
        weight: 0.9,
        keywords: ["racist", "racism", "slur", "homophobic", "transphobic", "nazi", "hate speech"],
        baseSeverity: 80
    },
    {
        key: "harassment",
        label: "Harassment / Bullying",
        weight: 0.75,
        keywords: ["harass", "bully", "targeting", "stalking", "witch hunt", "dogpile"],
        baseSeverity: 65
    },
    {
        key: "nsfw",
        label: "NSFW / Sexual / Gore",
        weight: 0.7,
        keywords: ["nsfw", "porn", "sexual", "nude", "gore", "graphic"],
        baseSeverity: 60
    },
    {
        key: "spam",
        label: "Spam / Flooding",
        weight: 0.55,
        keywords: ["spam", "flood", "wall of text", "spam ping", "mass ping"],
        baseSeverity: 45
    },
    {
        key: "ads",
        label: "Advertising / Self-promo",
        weight: 0.5,
        keywords: ["invite link", "self promo", "advertising", "promotion", "promo"],
        baseSeverity: 40
    },
    {
        key: "minor",
        label: "Minor Rulebreak / Low Impact",
        weight: 0.35,
        keywords: ["minor", "small", "light", "joke", "first time"],
        baseSeverity: 25
    }
];

const PUNISHMENT_LADDER = ["Warning", "Kick", "Temp Ban", "Server Ban", "Global Ban"];

function strictProfileFactor(profile) {
    switch (profile) {
        case "lenient": return 0.85;
        case "normal": return 1.0;
        case "strict": return 1.15;
        case "zero": return 1.35;
        default: return 1.0;
    }
}

function generateCaseFingerprint(text, userId) {
    const base = (text + "|" + userId).trim();
    let hash = 0;
    for (let i = 0; i < base.length; i++) {
        hash = ((hash << 5) - hash) + base.charCodeAt(i);
        hash |= 0;
    }
    const positive = Math.abs(hash);
    return "CASE-" + positive.toString(16).toUpperCase().slice(0, 8);
}

function analyseIncident(text, history, strictness, profile) {
    const lower = text.toLowerCase();
    const lengthFactor = Math.min(1.5, 0.6 + (lower.length / 350));
    const capsFactor = (() => {
        const caps = (text.match(/[A-Z]/g) || []).length;
        const letters = (text.match(/[a-zA-Z]/g) || []).length || 1;
        const ratio = caps / letters;
        if (ratio > 0.6) return 1.3;
        if (ratio > 0.35) return 1.12;
        return 1.0;
    })();

    const strictFactor = strictProfileFactor(profile) * (0.7 + (strictness / 100) * 0.8);
    const historyFactor = 1 + (history * 0.13);

    const categoryScores = [];
    let maxScore = 0;
    let primaryCategory = "Unclassified";
    let primaryKey = "none";
    let secondaryCategory = "None";
    let secondaryKey = "none";
    let baseSeverity = 20;

    CATEGORY_CONFIG.forEach(cat => {
        let hits = 0;
        cat.keywords.forEach(kw => {
            const regex = new RegExp("\\b" + kw.replace(/[.*+?^${}()|[\\]\\\\]/g, "\\$&") + "\\b", "gi");
            const matches = lower.match(regex);
            if (matches) hits += matches.length;
        });
        if (hits > 0) {
            let score = cat.baseSeverity + hits * 7;
            score *= cat.weight;
            categoryScores.push({ key: cat.key, label: cat.label, score: Math.round(score), hits });
        }
    });

    if (categoryScores.length === 0) {
        categoryScores.push({ key: "none", label: "Unclassified / General Misconduct", score: 25, hits: 0 });
        primaryCategory = "Unclassified / General Misconduct";
        primaryKey = "none";
        baseSeverity = 25;
        maxScore = 25;
    } else {
        categoryScores.sort((a, b) => b.score - a.score);
        primaryCategory = categoryScores[0].label;
        primaryKey = categoryScores[0].key;
        baseSeverity = categoryScores[0].score;
        maxScore = categoryScores[0].score;
        if (categoryScores[1]) {
            secondaryCategory = categoryScores[1].label;
            secondaryKey = categoryScores[1].key;
        }
    }

    let rawSeverity = maxScore;
    rawSeverity *= lengthFactor;
    rawSeverity *= capsFactor;
    rawSeverity = Math.max(0, Math.min(100, Math.round(rawSeverity)));

    let adjustedSeverity = rawSeverity;
    adjustedSeverity *= strictFactor;
    adjustedSeverity *= historyFactor;
    adjustedSeverity = Math.max(0, Math.min(100, Math.round(adjustedSeverity)));

    let confidence = 45 + categoryScores.length * 7;
    if (primaryKey === "threat" || primaryKey === "hate") confidence += 10;
    if (adjustedSeverity > 85) confidence += 5;
    if (adjustedSeverity < 30) confidence -= 5;
    if (categoryScores.length === 1 && categoryScores[0].hits <= 1) confidence -= 5;
    confidence = Math.max(30, Math.min(100, Math.round(confidence)));

    let punishment;
    if (adjustedSeverity >= 92 || primaryKey === "threat") {
        punishment = "Global Ban";
    } else if (adjustedSeverity >= 80) {
        punishment = "Server Ban";
    } else if (adjustedSeverity >= 65) {
        punishment = "Temp Ban";
    } else if (adjustedSeverity >= 45) {
        punishment = "Kick";
    } else {
        punishment = "Warning";
    }

    return {
        rawSeverity,
        adjustedSeverity,
        confidence,
        punishment,
        primaryCategory,
        primaryKey,
        secondaryCategory,
        secondaryKey,
        categoryScores,
        lengthFactor,
        capsFactor,
        strictFactor,
        historyFactor
    };
}

function buildExplanation(result) {
    const { adjustedSeverity, confidence, primaryCategory, punishment } = result;

    const sentence1 = `This case is classified under ${primaryCategory.toLowerCase()} with an adjusted severity score of ${adjustedSeverity} out of 100 after considering context and history.`;
    const sentence2 = `Given this severity and a confidence level of ${confidence}%, the most proportionate response is a ${punishment.toLowerCase()} to protect the community and clearly enforce the rules.`;

    return sentence1 + " " + sentence2;
}

function buildReasoningSummary(result, history, profile) {
    const reasons = [];

    reasons.push(`Primary category is **${result.primaryCategory}**, with raw severity ${result.rawSeverity} and adjusted severity ${result.adjustedSeverity}.`);

    if (result.secondaryCategory !== "None") {
        reasons.push(`Secondary signals detected in **${result.secondaryCategory}**, increasing overall risk profile.`);
    }

    if (history > 0) {
        reasons.push(`User has **${history} prior strike(s)**, which escalates the punishment ladder.`);
    } else {
        reasons.push("No prior strikes detected, so this is treated as a first-time incident.");
    }

    switch (profile) {
        case "lenient":
            reasons.push("Strictness profile is **Lenient**, slightly reducing escalation where possible.");
            break;
        case "normal":
            reasons.push("Strictness profile is **Normal**, balancing user benefit of the doubt with community safety.");
            break;
        case "strict":
            reasons.push("Strictness profile is **Strict**, prioritising community safety over leniency.");
            break;
        case "zero":
            reasons.push("Strictness profile is **Zero-tolerance**, heavily favouring maximum escalation for serious categories.");
            break;
    }

    return reasons;
}

function punishmentLadderContext(punishment) {
    const idx = PUNISHMENT_LADDER.indexOf(punishment);
    const down = PUNISHMENT_LADDER[idx - 1] || "–";
    const up = PUNISHMENT_LADDER[idx + 1] || "–";
    return { down, current: punishment, up };
}

function updateUI(result, history, profile, caseId) {
    document.getElementById("rawSeverityLabel").textContent = result.rawSeverity;
    document.getElementById("adjSeverityLabel").textContent = result.adjustedSeverity;
    document.getElementById("confidenceLabel").textContent = result.confidence + "%";

    document.getElementById("rawSeverityBar").style.width = result.rawSeverity + "%";
    document.getElementById("adjSeverityBar").style.width = result.adjustedSeverity + "%";
    document.getElementById("confidenceBar").style.width = result.confidence + "%";

    document.getElementById("punishmentLabel").textContent = result.punishment;
    document.getElementById("categoryLabel").textContent = result.primaryCategory;
    document.getElementById("secondaryLabel").textContent = result.secondaryCategory;

    const explanation = buildExplanation(result);
    document.getElementById("explanationBox").textContent = explanation;

    const reasoningList = document.getElementById("reasoningList");
    reasoningList.innerHTML = "";
    const reasons = buildReasoningSummary(result, history, profile);
    reasons.forEach(r => {
        const li = document.createElement("li");
        li.innerHTML = r;
        reasoningList.appendChild(li);
    });

    const list = document.getElementById("categoryList");
    list.innerHTML = "";
    result.categoryScores
        .sort((a, b) => b.score - a.score)
        .forEach(cat => {
            const div = document.createElement("div");
            div.className = "category-item";
            const name = document.createElement("span");
            name.className = "category-name";
            name.textContent = `${cat.label} (hits: ${cat.hits})`;
            const score = document.createElement("span");
            score.className = "category-score";
            score.textContent = cat.score;
            div.appendChild(name);
            div.appendChild(score);
            list.appendChild(div);
        });

    const ladder = punishmentLadderContext(result.punishment);
    document.getElementById("ladderDown").textContent = "Down: " + ladder.down;
    document.getElementById("ladderCurrent").textContent = "Current: " + ladder.current;
    document.getElementById("ladderUp").textContent = "Up: " + ladder.up;

    document.getElementById("caseIdBox").textContent = "Case fingerprint: " + caseId;
}

function sendToWebhook(user, id, incident, result, history, profile, caseId) {
    const explanation = buildExplanation(result);

    const payload = {
        embeds: [{
            title: "Moderation Decision",
            color: 0x5865F2,
            fields: [
                { name: "User", value: user || "Unknown", inline: true },
                { name: "User ID", value: id || "Unknown", inline: true },
                { name: "Case Fingerprint", value: caseId, inline: true },
                { name: "Incident", value: incident || "No description provided." },
                { name: "Primary Category", value: result.primaryCategory, inline: true },
                { name: "Secondary Category", value: result.secondaryCategory, inline: true },
                { name: "Punishment", value: result.punishment, inline: true },
                { name: "Raw Severity", value: result.rawSeverity.toString(), inline: true },
                { name: "Adjusted Severity", value: result.adjustedSeverity.toString(), inline: true },
                { name: "Confidence", value: result.confidence + "%", inline: true },
                { name: "History Strikes", value: history.toString(), inline: true },
                { name: "Strictness Profile", value: profile, inline: true },
                { name: "Explanation", value: explanation }
            ],
            footer: { text: "Ultra Advanced Heuristic Moderation Engine" },
            timestamp: new Date().toISOString()
        }]
    };

    document.getElementById("webhookStatus").textContent = "Webhook: sending...";
    document.getElementById("statusDot").style.background = "#faa81a";

    fetch(WEBHOOK_URL, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(payload)
    }).then(res => {
        if (res.ok) {
            document.getElementById("webhookStatus").textContent = "Webhook: delivered ✔";
            document.getElementById("statusDot").style.background = "#3ba55d";
        } else {
            document.getElementById("webhookStatus").textContent = "Webhook: error (" + res.status + ")";
            document.getElementById("statusDot").style.background = "#ed4245";
        }
    }).catch(() => {
        document.getElementById("webhookStatus").textContent = "Webhook: network error";
        document.getElementById("statusDot").style.background = "#ed4245";
    });
}

document.getElementById("history").addEventListener("input", e => {
    document.getElementById("historyLabel").textContent = e.target.value;
});
document.getElementById("strictness").addEventListener("input", e => {
    document.getElementById("strictnessLabel").textContent = e.target.value;
});

document.getElementById("runBtn").addEventListener("click", () => {
    const user = document.getElementById("username").value.trim();
    const id = document.getElementById("userid").value.trim();
    const incident = document.getElementById("incident").value.trim();
    const history = parseInt(document.getElementById("history").value, 10) || 0;
    const strictness = parseInt(document.getElementById("strictness").value, 10) || 50;
    const profile = document.getElementById("strictProfile").value;

    if (!incident) {
        alert("Please describe what happened before running the engine.");
        return;
    }

    document.getElementById("statusText").textContent = "Analysing incident with heuristic matrix...";
    const result = analyseIncident(incident, history, strictness, profile);
    const caseId = generateCaseFingerprint(incident, id);
    updateUI(result, history, profile, caseId);
    document.getElementById("statusText").textContent = "Decision generated. Sending to webhook...";
    sendToWebhook(user, id, incident, result, history, profile, caseId);
});
</script>
</body>
</html>
