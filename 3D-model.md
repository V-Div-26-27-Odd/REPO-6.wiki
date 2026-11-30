# <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Onshape CAD Models — Final Project</title>
  <style>
    :root {
      --bg: #0f172a;
      --card: #1e293b;
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --border: #334155;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 1100px;
      margin: 0 auto;
    }

    header {
      margin-bottom: 1.75rem;
    }

    header h1 {
      font-size: 1.8rem;
      margin-bottom: 0.4rem;
    }

    header p {
      color: var(--muted);
      font-size: 0.98rem;
    }

    .notice {
      background: rgba(56, 189, 248, 0.1);
      border: 1px solid rgba(56, 189, 248, 0.35);
      color: #e0f2fe;
      padding: 0.85rem 1rem;
      border-radius: 10px;
      font-size: 0.9rem;
      margin-bottom: 1.5rem;
    }

    .filters {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      margin-bottom: 1.5rem;
    }

    .filter-btn {
      background: var(--card);
      color: var(--text);
      border: 1px solid var(--border);
      padding: 0.45rem 0.9rem;
      border-radius: 999px;
      cursor: pointer;
      font-size: 0.88rem;
      transition: all 0.15s ease;
    }

    .filter-btn:hover,
    .filter-btn.active {
      background: var(--accent);
      color: #0f172a;
      border-color: var(--accent);
      font-weight: 600;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
      gap: 1.25rem;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .preview {
      height: 170px;
      background: #0b1120;
      display: flex;
      align-items: center;
      justify-content: center;
      color: var(--muted);
      font-size: 0.85rem;
      overflow: hidden;
      border-bottom: 1px solid var(--border);
    }

    .preview img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .card-body {
      padding: 1rem;
      flex: 1;
    }

    .tag {
      display: inline-block;
      font-size: 0.75rem;
      color: var(--accent);
      background: rgba(56, 189, 248, 0.12);
      padding: 0.15rem 0.55rem;
      border-radius: 6px;
      margin-bottom: 0.5rem;
    }

    .card-title {
      font-size: 1.1rem;
      margin-bottom: 0.35rem;
    }

    .card-desc {
      color: var(--muted);
      font-size: 0.9rem;
    }

    .card-footer {
      padding: 0.85rem 1rem;
      border-top: 1px solid var(--border);
      display: flex;
      gap: 0.6rem;
    }

    .btn {
      text-decoration: none;
      font-size: 0.85rem;
      padding: 0.45rem 0.75rem;
      border-radius: 8px;
      font-weight: 600;
      display: inline-block;
    }

    .btn-primary {
      background: var(--accent);
      color: #0f172a;
    }

    .btn-secondary {
      background: transparent;
      color: var(--text);
      border: 1px solid var(--border);
    }
  </style>
</head>
<body>
  <div class="container">
    <header>
      <h1>Final Project Eng Exp — Onshape Models</h1>
      <p>Browse the parts, closures, revolver mechanism, holder, and full assembly.</p>
    </header>

    <div class="notice">
      <strong>Note:</strong> Onshape blocks direct <code>&lt;iframe&gt;</code> embedding on external sites. Use <strong>Open in Onshape</strong> to inspect live geometry, or add exported <code>.glb</code> files and a <code>&lt;model-viewer&gt;</code> component for in-page 3D rotation.
    </div>

    <div class="filters" id="filters"></div>
    <div class="grid" id="modelGrid"></div>
  </div>

  <script>
    const DOC_BASE =
      "https://cad.onshape.com/documents/f6164d0c6d3f0a6a776c6115/w/beca777f4b3110a536964048";

    // Replace "<ELEMENT_ID>" for each tab by clicking that tab in Onshape and copying its /e/<id> segment.
    const MODELS = [
      {
        name: "base box",
        type: "Part Studio",
        description: "Main structural housing with mounting bosses and side cutouts.",
        image: "assets/base-box.png",
        url: `${DOC_BASE}/e/e255e8c1aa80248a5b09df44`
      },
      {
        name: "closure 1",
        type: "Part Studio",
        description: "Enclosure cover / closure component 1.",
        image: "assets/closure-1.png",
        url: `${DOC_BASE}/e/<CLOSURE_1_ELEMENT_ID>`
      },
      {
        name: "closure 2",
        type: "Part Studio",
        description: "Enclosure cover / closure component 2.",
        image: "assets/closure-2.png",
        url: `${DOC_BASE}/e/<CLOSURE_2_ELEMENT_ID>`
      },
      {
        name: "closure 3",
        type: "Part Studio",
        description: "Enclosure cover / closure component 3.",
        image: "assets/closure-3.png",
        url: `${DOC_BASE}/e/<CLOSURE_3_ELEMENT_ID>`
      },
      {
        name: "revolver",
        type: "Part Studio",
        description: "Rotating revolver component.",
        image: "assets/revolver.png",
        url: `${DOC_BASE}/e/<REVOLVER_ELEMENT_ID>`
      },
      {
        name: "rod for revolver",
        type: "Part Studio",
        description: "Shaft / rod supporting the revolver mechanism.",
        image: "assets/rod-for-revolver.png",
        url: `${DOC_BASE}/e/<ROD_ELEMENT_ID>`
      },
      {
        name: "holder",
        type: "Part Studio",
        description: "Support / mounting holder component.",
        image: "assets/holder.png",
        url: `${DOC_BASE}/e/<HOLDER_ELEMENT_ID>`
      },
      {
        name: "Assembly 1",
        type: "Assembly",
        description: "Full sub-assembly combining parts and mates.",
        image: "assets/assembly-1.png",
        url: `${DOC_BASE}/e/<ASSEMBLY_1_ELEMENT_ID>`
      }
    ];

    const categories = ["All", ...new Set(MODELS.map((m) => m.type))];
    let activeCategory = "All";

    const filtersEl = document.getElementById("filters");
    const gridEl = document.getElementById("modelGrid");

    function renderFilters() {
      filtersEl.innerHTML = "";
      categories.forEach((cat) => {
        const btn = document.createElement("button");
        btn.className = `filter-btn ${cat === activeCategory ? "active" : ""}`;
        btn.textContent = cat;
        btn.onclick = () => {
          activeCategory = cat;
          renderFilters();
          renderGrid();
        };
        filtersEl.appendChild(btn);
      });
    }

    function renderGrid() {
      const filtered =
        activeCategory === "All"
          ? MODELS
          : MODELS.filter((m) => m.type === activeCategory);

      gridEl.innerHTML = filtered
        .map(
          (model) => `
          <article class="card">
            <div>
              <div class="preview">
                <img
                  src="${model.image}"
                  alt="${model.name} preview"
                  onerror="this.replaceWith(Object.assign(document.createElement('span'), { textContent: 'Add image at ${model.image}' }))"
                />
              </div>
              <div class="card-body">
                <span class="tag">${model.type}</span>
                <h2 class="card-title">${model.name}</h2>
                <p class="card-desc">${model.description}</p>
              </div>
            </div>
            <div class="card-footer">
              <a class="btn btn-primary" href="${model.url}" target="_blank" rel="noopener noreferrer">
                Open in Onshape
              </a>
            </div>
          </article>
        `
        )
        .join("");
    }

    renderFilters();
    renderGrid();
  </script>
</body>
</html>