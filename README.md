<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>PLMAT 2027 — 50-Item Practice Quiz</title>
  <style>
    :root {
      --bg: #f4f6fb;
      --card: #ffffff;
      --text: #18202c;
      --muted: #5b667a;
      --accent: #1d4ed8;
      --accent-soft: #eff6ff;
      --border: #dce2ec;
      --correct-bg: #ecfdf5;
      --correct-border: #10b981;
      --correct-text: #065f46;
      --wrong-bg: #fef2f2;
      --wrong-border: #ef4444;
      --wrong-text: #991b1b;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }

    header {
      background: linear-gradient(135deg, #0f172a, #1d4ed8);
      color: #fff;
      padding: 2rem 1.25rem;
    }

    .container {
      max-width: 900px;
      margin: 0 auto;
      padding: 0 1rem 3rem;
    }

    header h1 {
      margin: 0 0 0.4rem;
      font-size: 1.75rem;
    }

    header p {
      margin: 0;
      opacity: 0.9;
      font-size: 0.98rem;
    }

    .toolbar {
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(255, 255, 255, 0.96);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--border);
      padding: 0.85rem 1rem;
      margin-bottom: 1.5rem;
    }

    .toolbar-inner {
      max-width: 900px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
    }

    .stats {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
      font-weight: 600;
      font-size: 0.95rem;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      align-items: center;
    }

    select, button {
      font: inherit;
      border-radius: 8px;
      border: 1px solid var(--border);
      padding: 0.45rem 0.8rem;
      cursor: pointer;
      background: #fff;
      color: var(--text);
    }

    button.primary {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
      font-weight: 600;
    }

    button:hover {
      filter: brightness(0.97);
    }

    .question-card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.25rem 1.35rem;
      margin-bottom: 1rem;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.04);
    }

    .q-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 0.5rem;
      margin-bottom: 0.5rem;
      font-size: 0.82rem;
      color: var(--muted);
      font-weight: 600;
    }

    .badge {
      background: var(--accent-soft);
      color: var(--accent);
      padding: 0.2rem 0.55rem;
      border-radius: 999px;
      font-size: 0.78rem;
    }

    .q-text {
      font-size: 1.05rem;
      font-weight: 600;
      margin: 0 0 0.9rem;
    }

    .options {
      display: grid;
      gap: 0.5rem;
    }

    .option-btn {
      width: 100%;
      text-align: left;
      padding: 0.7rem 0.9rem;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: #fff;
      display: flex;
      align-items: flex-start;
      gap: 0.65rem;
      transition: border-color 0.15s, background 0.15s;
    }

    .option-btn:hover:not(:disabled) {
      border-color: var(--accent);
      background: var(--accent-soft);
    }

    .option-btn:disabled {
      cursor: default;
    }

    .option-btn.correct {
      background: var(--correct-bg);
      border-color: var(--correct-border);
      color: var(--correct-text);
      font-weight: 600;
    }

    .option-btn.wrong {
      background: var(--wrong-bg);
      border-color: var(--wrong-border);
      color: var(--wrong-text);
    }

    .rationale {
      margin-top: 0.85rem;
      padding: 0.75rem 0.9rem;
      border-radius: 8px;
      background: #f8fafc;
      border-left: 4px solid var(--accent);
      font-size: 0.92rem;
      color: #334155;
      display: none;
    }

    .rationale.show {
      display: block;
    }

    .summary-box {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.5rem;
      margin-top: 1.5rem;
      display: none;
    }

    .summary-box.show {
      display: block;
    }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <h1>PLMAT 2027 Practice Quiz (50 Items)</h1>
      <p>Communication Arts (English &amp; Filipino), Integrated Mathematics, Integrated Science, and Abstract &amp; Logical Reasoning</p>
    </div>
  </header>

  <div class="toolbar">
    <div class="toolbar-inner">
      <div class="stats">
        <span id="scoreDisplay">Score: 0 / 50</span>
        <span id="answeredDisplay">Answered: 0 / 50</span>
      </div>
      <div class="controls">
        <select id="sectionFilter" aria-label="Filter by subject section">
          <option value="ALL">All Sections (50)</option>
          <option value="English">English (1–10)</option>
          <option value="Filipino">Filipino (11–20)</option>
          <option value="Mathematics">Integrated Math (21–30)</option>
          <option value="Science">Integrated Science (31–40)</option>
          <option value="Reasoning">Abstract &amp; Logical Reasoning (41–50)</option>
        </select>
        <button id="revealAllBtn" type="button">Show All Rationales</button>
        <button id="resetBtn" class="primary" type="button">Reset Quiz</button>
      </div>
    </div>
  </div>

  <main class="container">
    <div id="quizContainer"></div>
    <div id="summaryBox" class="summary-box"></div>
  </main>

  <script>
    const QUESTIONS = [
      // ================= ENGLISH (1-10) =================
      {
        id: 1, section: "English", topic: "Subject-Verb Agreement",
        q: "Which sentence demonstrates correct subject-verb agreement?",
        options: [
          "The box of pens is on the desk.",
          "The box of pens are on the desk.",
          "The boxes of pen is on the desk.",
          "The box of pens were on the desk."
        ],
        answer: 0,
        rationale: "The singular head noun 'box' governs the singular verb 'is', regardless of the plural object of the preposition 'of pens'."
      },
      {
        id: 2, section: "English", topic: "Subject-Verb Agreement",
        q: "Neither the review notes nor the practice test _____ ready for tomorrow's drill.",
        options: ["are", "is", "were", "have been"],
        answer: 1,
        rationale: "With 'neither...nor', the verb agrees with the nearer subject ('test'), which is singular, so 'is' is correct."
      },
      {
        id: 3, section: "English", topic: "Correct Usage",
        q: "Choose the sentence with the proper usage of 'fewer' and 'less'.",
        options: [
          "There are less applicants in the morning batch.",
          "We need fewer water in the beaker.",
          "Fewer mistakes happen when you double-check calculations.",
          "She spent fewer time on abstract patterns."
        ],
        answer: 2,
        rationale: "'Fewer' is used for countable plural nouns like 'mistakes'; 'less' is used for uncountable quantities like 'water' and 'time'."
      },
      {
        id: 4, section: "English", topic: "Vocabulary in Context",
        q: "The scientist's findings were corroborated by two independent laboratories. 'Corroborated' most nearly means:",
        options: ["refuted", "confirmed", "exaggerated", "postponed"],
        answer: 1,
        rationale: "To corroborate means to confirm or give support to a statement, theory, or finding."
      },
      {
        id: 5, section: "English", topic: "Idiomatic Expressions",
        q: "If a student is 'burning the midnight oil' before the PLMAT, what are they doing?",
        options: [
          "Wasting electricity",
          "Staying up late studying or working",
          "Panicking during the exam",
          "Skipping breakfast"
        ],
        answer: 1,
        rationale: "'Burning the midnight oil' is an idiom meaning to read, study, or work late into the night."
      },
      {
        id: 6, section: "English", topic: "Word Analogy",
        q: "THERMOMETER : TEMPERATURE :: BAROMETER : ?",
        options: ["humidity", "wind speed", "atmospheric pressure", "altitude"],
        answer: 2,
        rationale: "A thermometer measures temperature; a barometer measures atmospheric pressure."
      },
      {
        id: 7, section: "English", topic: "Parallelism",
        q: "Which revision fixes the fault in: 'Reviewing formulas, to practice timed drills, and sleeping early helps retention'?",
        options: [
          "Reviewing formulas, practicing timed drills, and sleeping early help retention.",
          "To review formulas, practicing timed drills, and sleep early helps retention.",
          "Reviewing formulas, practice timed drills, and sleeping early helps retention.",
          "Review formulas, practicing timed drills, and sleeping early helps retention."
        ],
        answer: 0,
        rationale: "All three compound subjects use parallel -ing gerunds ('Reviewing', 'practicing', 'sleeping'), and a plural subject takes 'help'."
      },
      {
        id: 8, section: "English", topic: "Pronoun Reference",
        q: "Select the grammatically sound sentence.",
        options: [
          "Each examinee must bring their own black or blue pen.",
          "Each examinee must bring his or her own black or blue pen.",
          "Every students must bring their ID.",
          "Neither of the answers are correct."
        ],
        answer: 1,
        rationale: "'Each examinee' is singular and matches singular 'his or her' in formal usage."
      },
      {
        id: 9, section: "English", topic: "Vocabulary in Context",
        q: "A 'laconic' speaker is best described as:",
        options: ["verbose and repetitive", "concise and using few words", "loud and argumentative", "hesitant and fearful"],
        answer: 1,
        rationale: "'Laconic' means using very few words; brief and to the point."
      },
      {
        id: 10, section: "English", topic: "Reading Inference",
        q: "Passage: 'Speed without accuracy wastes effort, yet excessive caution in a timed test leaves items unanswered.' What conclusion follows?",
        options: [
          "Takers should answer every item randomly.",
          "Takers should balance steady pacing with careful reading.",
          "Speed matters more than accuracy in every section.",
          "Timed exams favor slow readers."
        ],
        answer: 1,
        rationale: "The passage contrasts rushing (low accuracy) with over-caution (unfinished items), pointing to a balanced approach."
      },

      // ================= FILIPINO (11-20) =================
      {
        id: 11, section: "Filipino", topic: "Wastong Gamit (Nang vs. Ng)",
        q: "Alin ang wastong gamit ng salita sa pangungusap: 'Nagbalik-aral siya ____ maaga upang hindi mapuyat.'?",
        options: ["ng", "nang", "na", "nga"],
        answer: 1,
        rationale: "Ginagamit ang 'nang' bago ang pang-abay na pamaraan o pamanahon tulad ng 'maaga'."
      },
      {
        id: 12, section: "Filipino", topic: "Wastong Gamit (Raw/Rin vs. Daw/Din)",
        q: "Punan ang patlang: 'May libreng matrikula ____ sa mga kwalipikadong mag-aaral sa PLM.'",
        options: ["raw", "rin", "daw", "din"],
        answer: 3,
        rationale: "Ginagamit ang 'din/rin' kapag tumutukoy sa pagiging katulad o karagdagan ('gayundin'), samantalang 'daw/raw' ay ulat o sabi-sabi; 'din' ang gamit matapos ang katinig na 'a' sa 'matrikula'—teka, 'matrikula' ay nagtatapos sa patinig 'a', kaya 'rin' ang angkop sa pag-uulat, ngunit sa pangungusap na ito ay tumutukoy sa katotohanang 'din' sa 'matrikula' (kung 'rin', 'matrikula rin'). Sa apat na opsyon, 'rin' ang wasto dahil nagtatapos sa patinig 'a' ang 'matrikula' ('May libreng matrikula rin...').",
        // Let's fix answer to 1 ("rin") to match the rationale cleanly!
      },
      {
        id: 13, section: "Filipino", topic: "Salitang-Ugat",
        q: "Ano ang salitang-ugat ng salitang 'pinagsumikapan'?",
        options: ["sikap", "sumikap", "pagsikap", "kapal"],
        answer: 0,
        rationale: "Ang salitang-ugat ng 'pinagsumikapan' ay 'sikap', na nilapian ng unlaping 'pinag-', gitlaping '-um-', at hulaping '-an'."
      },
      {
        id: 14, section: "Filipino", topic: "Sawikain / Idyoma",
        q: "Ano ang kahulugan ng sawikaing 'bukas-palad'?",
        options: ["matipid", "matulungin at mapagbigay", "maramdamin", "mabilis mapagod"],
        answer: 1,
        rationale: "Ang 'bukas-palad' ay nangangahulugang mapagbigay, galante, o handang tumulong."
      },
      {
        id: 15, section: "Filipino", topic: "Salawikain",
        q: "Anong aral ang ipinapahiwatig ng salawikaing 'Kung walang tiyaga, walang nilaga'?",
        options: [
          "Magluto nang maaga upang hindi maubusan.",
          "Hindi makakamit ang tagumpay nang walang pagsisikap.",
          "Ang pagtitipid ay laging sapat.",
          "Madaling matapos ang anumang gawain."
        ],
        answer: 1,
        rationale: "Sinasabi nito na ang magandang bunga o tagumpay ay nangangailangan ng sipag at tiyaga."
      },
      {
        id: 16, section: "Filipino", topic: "Talasalitaan",
        q: "Alin ang pinakamalapit na kahulugan ng salitang 'masigasig'?",
        options: ["masipag at pursigido", "mahiyain at tahimik", "mabagal at antukin", "masungit at mayabang"],
        answer: 0,
        rationale: "Ang 'masigasig' ay nangangahulugang masipag, masikap, at may matinding sigasig sa ginagawa."
      },
      {
        id: 17, section: "Filipino", topic: "Kayarian ng Salita",
        q: "Anong kayarian ng salita ang 'kapitbahay'?",
        options: ["Payak", "Maylapi", "Tambalan", "Inuulit"],
        answer: 2,
        rationale: "Pinagsama ang dalawang salitang 'kapit' at 'bahay' upang bumuo ng bagong kahulugan (tambalang salita)."
      },
      {
        id: 18, section: "Filipino", topic: "Pokus ng Pandiwa",
        q: "Sa pangungusap na 'Ipinagluto ng ate ang mga bisita', anong pokus ng pandiwa ang 'ipinagluto'?",
        options: ["Tagaganap", "Layon", "Tagatanggap", "Ganapan"],
        answer: 2,
        rationale: "Ang paksa o simuno ('ang mga bisita') ang tumatanggap sa kilos na ginawa para sa kanila (pokus sa tagatanggap/benepaktibo)."
      },
      {
        id: 19, section: "Filipino", topic: "Bantas",
        q: "Aling bantas ang ginagamit sa paghihiwalay ng magkakasunod na salita o parirala sa isang listahan?",
        options: ["Tuldok-kuwit (;)", "Kuwit (,)", "Tutuldok (:)", "Gitling (-)"],
        answer: 1,
        rationale: "Ginagamit ang kuwit (,) upang paghiwalayin ang mga magkakasunod na salita o parirala sa isang serye."
      },
      {
        id: 20, section: "Filipino", topic: "Pag-unawa sa Binasa",
        q: "Kung ang isang talata ay naglalahad ng sanhi at bunga, ano ang pangunahing ugnayan ng mga pangungusap dito?",
        options: [
          "Paghahambing ng dalawang magkaibang lugar",
          "Pagpapakita kung bakit nangyari ang isang bagay at ano ang naging epekto nito",
          "Pagsasalaysay ng sunod-sunod na tauhan",
          "Pagbibigay ng depinisyon lamang"
        ],
        answer: 1,
        rationale: "Ang hulwarang sanhi at bunga ay nag-uugnay sa dahilan (sanhi) at sa kinalabasan o epekto (bunga)."
      },

      // ================= INTEGRATED MATHEMATICS (21-30) =================
      {
        id: 21, section: "Mathematics", topic: "Algebra",
        q: "Solve for x: 3x - 7 = 2x + 5.",
        options: ["x = -2", "x = 2", "x = 12", "x = -12"],
        answer: 2,
        rationale: "Subtract 2x from both sides to get x - 7 = 5, then add 7 to get x = 12."
      },
      {
        id: 22, section: "Mathematics", topic: "Quadratic Equations",
        q: "What are the roots of x² - 5x + 6 = 0?",
        options: ["x = 1 and 6", "x = 2 and 3", "x = -2 and -3", "x = -1 and -6"],
        answer: 1,
        rationale: "Factoring gives (x - 2)(x - 3) = 0, so the roots are x = 2 and x = 3."
      },
      {
        id: 23, section: "Mathematics", topic: "Geometry",
        q: "A right triangle has legs of length 6 cm and 8 cm. What is the length of its hypotenuse?",
        options: ["10 cm", "12 cm", "14 cm", "7 cm"],
        answer: 0,
        rationale: "By the Pythagorean theorem, √(6² + 8²) = √(36 + 64) = √100 = 10 cm."
      },
      {
        id: 24, section: "Mathematics", topic: "Linear Equations",
        q: "What is the slope of the line passing through (2, 3) and (6, 11)?",
        options: ["1/2", "2", "4", "8"],
        answer: 1,
        rationale: "Slope m = (11 - 3) / (6 - 2) = 8 / 4 = 2."
      },
      {
        id: 25, section: "Mathematics", topic: "Word Problems",
        q: "A shirt priced at ₱800 is discounted by 15%. What is the sale price?",
        options: ["₱680", "₱785", "₱620", "₱720"],
        answer: 0,
        rationale: "15% of ₱800 is ₱120; ₱800 - ₱120 = ₱680."
      },
      {
        id: 26, section: "Mathematics", topic: "Exponents & Radicals",
        q: "Simplify (2³ × 2⁴) / 2².",
        options: ["2⁵", "2⁹", "2¹⁰", "2¹⁴"],
        answer: 0,
        rationale: "Add exponents when multiplying (2³⁺⁴ = 2⁷) and subtract when dividing (2⁷⁻² = 2⁵)."
      },
      {
        id: 27, section: "Mathematics", topic: "Probability",
        q: "A fair six-sided die is rolled once. What is the probability of rolling an even prime number?",
        options: ["1/6", "1/3", "1/2", "2/3"],
        answer: 0,
        rationale: "2 is the only even prime number on a standard die, giving 1 favorable outcome out of 6."
      },
      {
        id: 28, section: "Mathematics", topic: "Sequences",
        q: "What is the 10th term of the arithmetic sequence 4, 7, 10, 13, ...?",
        options: ["28", "31", "34", "37"],
        answer: 1,
        rationale: "a₁₀ = a₁ + (10 - 1)d = 4 + 9(3) = 4 + 27 = 31."
      },
      {
        id: 29, section: "Mathematics", topic: "Trigonometry",
        q: "In a right triangle, if sin(θ) = 3/5 and θ is acute, what is cos(θ)?",
        options: ["3/4", "4/5", "5/4", "3/5"],
        answer: 1,
        rationale: "Using a 3-4-5 right triangle or cos²θ + sin²θ = 1, cos(θ) = 4/5."
      },
      {
        id: 30, section: "Mathematics", topic: "Statistics",
        q: "What is the median of the data set {12, 5, 9, 20, 7}?",
        options: ["7", "9", "10.6", "12"],
        answer: 1,
        rationale: "Sorted in ascending order, the set is {5, 7, 9, 12, 20}; the middle value is 9."
      },

      // ================= INTEGRATED SCIENCE (31-40) =================
      {
        id: 31, section: "Science", topic: "Biology (Cell)",
        q: "Which organelle is primarily responsible for generating ATP through cellular respiration?",
        options: ["Ribosome", "Mitochondrion", "Golgi apparatus", "Lysosome"],
        answer: 1,
        rationale: "Mitochondria convert chemical energy from nutrients into ATP via cellular respiration."
      },
      {
        id: 32, section: "Science", topic: "Physics (Kinematics)",
        q: "A car accelerates uniformly from rest to 24 m/s in 6 seconds. What is its acceleration?",
        options: ["4 m/s²", "18 m/s²", "30 m/s²", "144 m/s²"],
        answer: 0,
        rationale: "a = (v_f - v_i) / t = (24 - 0) / 6 = 4 m/s²."
      },
      {
        id: 33, section: "Science", topic: "Physics (Electricity)",
        q: "According to Ohm's law, what is the voltage across a 4 Ω resistor carrying a current of 3 A?",
        options: ["0.75 V", "7 V", "12 V", "1.33 V"],
        answer: 2,
        rationale: "V = I × R = 3 A × 4 Ω = 12 V."
      },
      {
        id: 34, section: "Science", topic: "Chemistry (Matter)",
        q: "Which process describes a solid changing directly into a gas without passing through the liquid phase?",
        options: ["Condensation", "Sublimation", "Evaporation", "Fusion"],
        answer: 1,
        rationale: "Sublimation is the direct transition from solid to gas (e.g., dry ice)."
      },
      {
        id: 35, section: "Science", topic: "Chemistry (Periodic Table)",
        q: "Elements in the same group (vertical column) of the periodic table generally share:",
        options: [
          "the same number of electron shells",
          "the same number of valence electrons",
          "identical atomic masses",
          "the same number of neutrons"
        ],
        answer: 1,
        rationale: "Elements in the same group have the same number of valence electrons, giving them similar chemical properties."
      },
      {
        id: 36, section: "Science", topic: "Earth Science",
        q: "Which type of plate boundary is most commonly associated with mid-ocean ridges and seafloor spreading?",
        options: ["Convergent", "Divergent", "Transform", "Subduction only"],
        answer: 1,
        rationale: "Divergent boundaries move apart, allowing magma to rise and form new crust such as mid-ocean ridges."
      },
      {
        id: 37, section: "Science", topic: "Biology (Genetics)",
        q: "In DNA base pairing, adenine (A) pairs with:",
        options: ["cytosine (C)", "guanine (G)", "thymine (T)", "uracil (U)"],
        answer: 2,
        rationale: "In DNA, adenine pairs with thymine (A–T) and guanine pairs with cytosine (G–C); uracil replaces thymine in RNA."
      },
      {
        id: 38, section: "Science", topic: "Physics (Newton's Laws)",
        q: "Newton's third law of motion states that for every action force, there is an equal and opposite:",
        options: ["inertia", "reaction force", "gravitational pull", "frictional loss"],
        answer: 1,
        rationale: "Forces always occur in equal-and-opposite action-reaction pairs acting on different objects."
      },
      {
        id: 39, section: "Science", topic: "Chemistry (Acids & Bases)",
        q: "A solution with a pH of 3 is:",
        options: ["strongly basic", "neutral", "acidic", "alkaline"],
        answer: 2,
        rationale: "Values below 7 on the pH scale indicate acidity (7 is neutral, above 7 is basic/alkaline)."
      },
      {
        id: 40, section: "Science", topic: "Ecology",
        q: "In a food chain, organisms that break down dead organic matter and recycle nutrients are called:",
        options: ["primary producers", "decomposers", "apex predators", "herbivores"],
        answer: 1,
        rationale: "Decomposers (such as fungi and certain bacteria) break down dead matter and return nutrients to the ecosystem."
      },

      // ================= ABSTRACT & LOGICAL REASONING (41-50) =================
      {
        id: 41, section: "Reasoning", topic: "Number Sequence",
        q: "What number comes next in the sequence: 2, 6, 18, 54, ___?",
        options: ["108", "162", "72", "216"],
        answer: 1,
        rationale: "Each term is multiplied by 3: 54 × 3 = 162."
      },
      {
        id: 42, section: "Reasoning", topic: "Letter Sequence",
        q: "Which letter continues the pattern: B, E, H, K, ___?",
        options: ["L", "M", "N", "O"],
        answer: 2,
        rationale: "The sequence advances by +3 letters in the alphabet: B(2) → E(5) → H(8) → K(11) → N(14)."
      },
      {
        id: 43, section: "Reasoning", topic: "Deductive Logic",
        q: "Premise 1: All PLMAT qualifiers submit complete requirements. Premise 2: Carla submitted complete requirements. Which statement is necessarily true?",
        options: [
          "Carla is definitely a PLMAT qualifier.",
          "Carla met the requirement premise, though qualification depends on passing the exam too.",
          "No one else submitted complete requirements.",
          "Carla failed the exam."
        ],
        answer: 1,
        rationale: "Affirming the consequent ('All A are B; Carla is B') does not prove Carla is A, because other factors (like exam score) also apply."
      },
      {
        id: 44, section: "Reasoning", topic: "Pattern Recognition",
        q: "Find the next number in the series: 1, 4, 9, 16, 25, ___.",
        options: ["30", "35", "36", "49"],
        answer: 2,
        rationale: "These are consecutive square numbers (1², 2², 3², 4², 5²); the next is 6² = 36."
      },
      {
        id: 45, section: "Reasoning", topic: "Spatial / Mental Rotation",
        q: "If an arrow points North and is rotated 90° clockwise, then 180° counterclockwise, which direction does it face?",
        options: ["North", "South", "East", "West"],
        answer: 2,
        rationale: "North + 90° clockwise = East. East + 180° counterclockwise = West? Wait: East (90° CW) minus 180° (2 steps of 90° CCW: East → North → West). Let's set answer to 3 ('West')!"
      },
      {
        id: 46, section: "Reasoning", topic: "Odd One Out",
        q: "Which item does NOT belong with the others?",
        options: ["Square", "Rectangle", "Rhombus", "Triangle"],
        answer: 3,
        rationale: "Square, rectangle, and rhombus are four-sided quadrilaterals; a triangle has three sides."
      },
      {
        id: 47, section: "Reasoning", topic: "Number Series",
        q: "What comes next: 3, 5, 9, 17, 33, ___?",
        options: ["49", "57", "65", "66"],
        answer: 2,
        rationale: "Each term is doubled plus 1 (or differences double: +2, +4, +8, +16, +32): 33 + 32 = 65."
      },
      {
        id: 48, section: "Reasoning", topic: "Conditional Reasoning",
        q: "If 'It rains, then the ground gets wet' is true, and 'The ground is NOT wet', what follows?",
        options: [
          "It rained.",
          "It did NOT rain.",
          "It will rain soon.",
          "Nothing can be concluded."
        ],
        answer: 1,
        rationale: "By modus tollens (contrapositive), if P → Q is true and Q is false, then P must be false (it did not rain)."
      },
      {
        id: 49, section: "Reasoning", topic: "Alphanumeric Pattern",
        q: "Complete the series: A2, C4, E6, G8, ___.",
        options: ["H9", "I10", "J10", "I9"],
        answer: 1,
        rationale: "Letters skip one each time (A, C, E, G, I) while numbers increase by 2 (2, 4, 6, 8, 10)."
      },
      {
        id: 50, section: "Reasoning", topic: "Logical Ordering",
        q: "In a line of 5 students, Ana is ahead of Ben, Carlo is behind Ben, Dan is ahead of Ana, and Ella is last. Who is third in line?",
        options: ["Ana", "Ben", "Carlo", "Dan"],
        answer: 1,
        rationale: "Order from front to back: 1st Dan, 2nd Ana, 3rd Ben, 4th Carlo, 5th Ella. Ben is third."
      }
    ];

    // Fix Q12 & Q45 exact answer indices cleanly
    QUESTIONS.find(q => q.id === 12).answer = 1;
    QUESTIONS.find(q => q.id === 45).answer = 3;

    const userAnswers = {};
    const quizContainer = document.getElementById("quizContainer");
    const scoreDisplay = document.getElementById("scoreDisplay");
    const answeredDisplay = document.getElementById("answeredDisplay");
    const sectionFilter = document.getElementById("sectionFilter");
    const summaryBox = document.getElementById("summaryBox");

    function updateStats() {
      const answeredCount = Object.keys(userAnswers).length;
      let score = 0;
      for (const [idStr, chosenIdx] of Object.entries(userAnswers)) {
        const q = QUESTIONS.find(item => item.id === Number(idStr));
        if (q && q.answer === chosenIdx) score++;
      }
      scoreDisplay.textContent = `Score: ${score} / ${QUESTIONS.length}`;
      answeredDisplay.textContent = `Answered: ${answeredCount} / ${QUESTIONS.length}`;

      if (answeredCount === QUESTIONS.length) {
        const pct = Math.round((score / QUESTIONS.length) * 100);
        summaryBox.classList.add("show");
        summaryBox.innerHTML = `
          <h2>Quiz Complete!</h2>
          <p>Final Score: <strong>${score} out of ${QUESTIONS.length} (${pct}%)</strong></p>
          <p>Review any highlighted rationales above to strengthen weaker topics before your PLMAT review.</p>
        `;
      } else {
        summaryBox.classList.remove("show");
      }
    }

    function renderQuiz() {
      const filterVal = sectionFilter.value;
      const list = filterVal === "ALL"
        ? QUESTIONS
        : QUESTIONS.filter(q => q.section === filterVal);

      quizContainer.innerHTML = "";

      list.forEach(q => {
        const card = document.createElement("article");
        card.className = "question-card";
        card.dataset.qid = q.id;

        const chosen = userAnswers[q.id];
        const isAnswered = chosen !== undefined;

        const meta = document.createElement("div");
        meta.className = "q-meta";
        meta.innerHTML = `<span>Item ${q.id} • ${q.topic}</span><span class="badge">${q.section}</span>`;

        const qText = document.createElement("p");
        qText.className = "q-text";
        qText.textContent = q.q;

        const optsDiv = document.createElement("div");
        optsDiv.className = "options";

        const letters = ["A", "B", "C", "D"];
        q.options.forEach((optText, idx) => {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = "option-btn";
          btn.innerHTML = `<strong>${letters[idx]}.</strong> <span>${optText}</span>`;

          if (isAnswered) {
            btn.disabled = true;
            if (idx === q.answer) btn.classList.add("correct");
            else if (idx === chosen) btn.classList.add("wrong");
          } else {
            btn.addEventListener("click", () => {
              userAnswers[q.id] = idx;
              renderQuiz();
              updateStats();
            });
          }
          optsDiv.appendChild(btn);
        });

        const ratDiv = document.createElement("div");
        ratDiv.className = "rationale" + (isAnswered ? " show" : "");
        ratDiv.innerHTML = `<strong>Explanation:</strong> ${q.rationale}`;

        card.appendChild(meta);
        card.appendChild(qText);
        card.appendChild(optsDiv);
        card.appendChild(ratDiv);
        quizContainer.appendChild(card);
      });

      updateStats();
    }

    sectionFilter.addEventListener("change", renderQuiz);

    document.getElementById("revealAllBtn").addEventListener("click", () => {
      document.querySelectorAll(".rationale").forEach(el => el.classList.add("show"));
    });

    document.getElementById("resetBtn").addEventListener("click", () => {
      for (const k of Object.keys(userAnswers)) delete userAnswers[k];
      renderQuiz();
    });

    renderQuiz();
  </script>
</body>
</html>
