---
tipo: dashboard-general
created: 2025-11-19
cssclasses:
  - dashboard-view
---

```dataviewjs
const today = moment();
const tipos = ["tecnica", "nota_estudio", "captura_rapida"];
const allPages = dv.pages("").where(p => tipos.includes(p.tipo_nota));

const hoyPages = allPages.where(p => p.area && p["proxima-revision"] && moment(p["proxima-revision"].toString()).isSameOrBefore(today, 'day'));
const semanaPages = allPages.where(p => {
    if (!p.area || !p["proxima-revision"]) return false;
    const m = moment(p["proxima-revision"].toString());
    return m.isAfter(today, 'day') && m.isSameOrBefore(moment().add(7, 'days'), 'day');
});
const completas = allPages.where(p => p.area && p["nivel-comprension"] && p["proxima-revision"]);
const porProcesar = allPages.where(p => p.status === "🔴 Por procesar" || p.status === "por_procesar");
const dominadas = allPages.where(p => ["✅", "🎯", "dominado", "experto"].includes(p["nivel-comprension"]));
const pctDominio = Math.round((dominadas.length / (allPages.length || 1)) * 100);

const bannerEl = dv.el("div", "");
bannerEl.innerHTML = `
<div class="dash-header-banner">
<div>
<h1 class="dash-header-title">📊 Control de Estudio</h1>
<div class="dash-header-subtitle">Monitoreo activo de repaso espaciado, comprensión y áreas de conocimiento</div>
</div>
<div class="dash-date-badge">📅 ${today.format('dddd, D [de] MMMM [de] YYYY')}</div>
</div>

<div class="dash-kpi-grid">
<div class="dash-kpi-card ${hoyPages.length > 0 ? 'kpi-urgent' : 'kpi-success'}">
<div class="dash-kpi-top">
<span class="dash-kpi-label">Urgente Hoy</span>
<span class="dash-kpi-icon">${hoyPages.length > 0 ? '🚨' : '✨'}</span>
</div>
<div class="dash-kpi-value">${hoyPages.length}</div>
<div class="dash-kpi-meta">${hoyPages.length > 0 ? 'Temas pendientes de repaso' : 'Todo al día por hoy'}</div>
</div>

<div class="dash-kpi-card kpi-warning">
<div class="dash-kpi-top">
<span class="dash-kpi-label">Esta Semana</span>
<span class="dash-kpi-icon">📅</span>
</div>
<div class="dash-kpi-value">${semanaPages.length}</div>
<div class="dash-kpi-meta">Próximos 7 días</div>
</div>

<div class="dash-kpi-card kpi-info">
<div class="dash-kpi-top">
<span class="dash-kpi-label">Total Notas</span>
<span class="dash-kpi-icon">📚</span>
</div>
<div class="dash-kpi-value">${allPages.length}</div>
<div class="dash-kpi-meta">${completas.length} listas para estudio</div>
</div>

<div class="dash-kpi-card kpi-success">
<div class="dash-kpi-top">
<span class="dash-kpi-label">Dominadas</span>
<span class="dash-kpi-icon">🎯</span>
</div>
<div class="dash-kpi-value">${dominadas.length}</div>
<div class="dash-kpi-meta">${pctDominio}% de dominio global</div>
</div>

<div class="dash-kpi-card ${porProcesar.length > 0 ? 'kpi-purple' : 'kpi-success'}">
<div class="dash-kpi-top">
<span class="dash-kpi-label">Por Procesar</span>
<span class="dash-kpi-icon">📥</span>
</div>
<div class="dash-kpi-value">${porProcesar.length}</div>
<div class="dash-kpi-meta">${porProcesar.length > 0 ? 'Bandeja de entrada' : 'Inbox limpio'}</div>
</div>
</div>
`;
```

---

## 🔴 URGENTE: Temas para HOY

```dataviewjs
const today = moment();
const tipos = ["tecnica", "nota_estudio", "captura_rapida"];
const urgentes = dv.pages("").where(p => 
    tipos.includes(p.tipo_nota) && 
    p.area && 
    p["proxima-revision"] && 
    moment(p["proxima-revision"].toString()).isSameOrBefore(today, 'day')
).sort(p => p.area, 'asc');

if (urgentes.length === 0) {
    const okBox = dv.el("div", "");
    okBox.innerHTML = `
<div style="background: var(--background-secondary); border: 1px dashed var(--dash-success, #10b981); border-radius: 8px; padding: 18px; text-align: center; color: var(--text-normal); margin: 12px 0;">
🎉 <b>¡Estás al día!</b> No tienes temas pendientes de repaso para hoy. Puedes avanzar temas nuevos o revisar tu bandeja de entrada.
</div>
    `;
} else {
    dv.table(
        ["Tema", "📚 Área", "Nivel", "⏱️ Repaso", "📅 Fecha"],
        urgentes.map(p => [
            p.file.link,
            `<span class="pill-badge pill-neutral">${p.area}</span>`,
            `<span class="pill-badge pill-warning">${p["nivel-comprension"] || "Sin nivel"}</span>`,
            p["tiempo-repaso"] ? `<span class="pill-badge pill-neutral">⏱️ ${p["tiempo-repaso"]}</span>` : "-",
            `<span class="pill-badge pill-urgent">${p["proxima-revision"]}</span>`
        ])
    );
}
```

---

## 🎯 Vista Global de Áreas

```dataviewjs
const tipos = ["tecnica", "nota_estudio", "captura_rapida"];
const paginas = dv.pages("").where(p => tipos.includes(p.tipo_nota) && p.area);
const areaMap = new Map();

for (const p of paginas) {
    const area = String(p.area);
    if (!areaMap.has(area)) {
        areaMap.set(area, {
            total: 0,
            dominadas: 0,
            porProcesar: 0,
            proxima: null,
            hito: null,
            estado: "🟢 Al día"
        });
    }
    const data = areaMap.get(area);
    data.total += 1;
    if (p.status === "🔴 Por procesar" || p.status === "por_procesar") data.porProcesar += 1;
    if (["✅", "🎯", "dominado", "experto"].includes(p["nivel-comprension"])) data.dominadas += 1;
    if (p["hito-importante"]) data.hito = p["hito-importante"];
    if (p.estado) data.estado = p.estado;

    const fecha = p["proxima-revision"];
    if (fecha) {
        if (!data.proxima || fecha < data.proxima) {
            data.proxima = fecha;
        }
    }
}

let cardsHtml = '<div class="dash-areas-grid">';
const sortedAreas = [...areaMap.entries()].sort(([a], [b]) => a.localeCompare(b));

for (const [area, info] of sortedAreas) {
    const pct = Math.round((info.dominadas / (info.total || 1)) * 100);
    const badgeClass = info.porProcesar > 0 ? "pill-warning" : "pill-success";
    const fechaTexto = info.proxima ? `📅 ${info.proxima}` : "Sin fecha";
    const hitoHtml = info.hito ? `<div class="dash-area-milestone">🎯 <b>Hito:</b> ${info.hito}</div>` : '';

    cardsHtml += `
<div class="dash-area-card">
<div class="dash-area-card-header">
<div class="dash-area-name">📚 ${area}</div>
<span class="pill-badge ${badgeClass}">${info.total} notas</span>
</div>
<div class="dash-area-stats-row">
<span>Dominio: <b>${pct}%</b> (${info.dominadas}/${info.total})</span>
<span>${info.porProcesar > 0 ? `⚠️ ${info.porProcesar} pendientes` : `✅ Al día`}</span>
</div>
<div class="dash-progress-track">
<div class="dash-progress-fill" style="width: ${pct}%"></div>
</div>
<div class="dash-area-stats-row" style="margin-top: 6px;">
<span style="font-size: 0.75rem; color: var(--text-muted);">${fechaTexto}</span>
</div>
${hitoHtml}
</div>
`;
}
cardsHtml += '</div>';

const areasEl = dv.el("div", "");
areasEl.innerHTML = cardsHtml;
```

---

## 🟡 Esta Semana (Próximos 7 días)

```dataviewjs
const today = moment();
const endOfWeek = moment().add(7, 'days');
const tipos = ["tecnica", "nota_estudio", "captura_rapida"];

const semana = dv.pages("").where(p => {
    if (!p.area || !p["proxima-revision"] || !tipos.includes(p.tipo_nota)) return false;
    const m = moment(p["proxima-revision"].toString());
    return m.isAfter(today, 'day') && m.isSameOrBefore(endOfWeek, 'day');
}).sort(p => p["proxima-revision"], 'asc');

if (semana.length === 0) {
    const emptyBox = dv.el("div", "");
    emptyBox.innerHTML = `
<div style="background: var(--background-secondary); border: 1px dashed var(--dash-card-border); border-radius: 8px; padding: 14px; text-align: center; color: var(--text-muted); margin: 12px 0;">
📅 No hay repasos agendados para los próximos 7 días.
</div>
    `;
} else {
    dv.table(
        ["Tema", "Área", "📅 Fecha", "Cuenta Regresiva", "Nivel"],
        semana.map(p => {
            const fechaMom = moment(p["proxima-revision"].toString());
            const diasFaltan = fechaMom.diff(today, 'days') + 1;
            const diasTxt = diasFaltan === 1 ? "Mañana" : `En ${diasFaltan} días`;
            return [
                p.file.link,
                `<span class="pill-badge pill-neutral">${p.area}</span>`,
                p["proxima-revision"],
                `<span class="pill-badge pill-warning">${diasTxt}</span>`,
                p["nivel-comprension"] || "-"
            ];
        })
    );
}
```

---

## 🔍 Control de Calidad y Mantenimiento

<details open>
<summary><b>📚 Notas Completas (Listas para estudiar)</b></summary>
<br>

```dataview
TABLE WITHOUT ID
  file.link as "Tema",
  area as "Área",
  status as "Estado",
  nivel-comprension as "Nivel",
  proxima-revision as "📅 Próxima Revisión"
FROM ""
WHERE contains(list("tecnica", "nota_estudio", "captura_rapida"), tipo_nota)
  AND area
  AND nivel-comprension
  AND proxima-revision
SORT proxima-revision ASC
```

</details>

<br>

<details>
<summary><b>⚠️ Notas Incompletas (Necesitan actualizar Frontmatter)</b></summary>
<br>

```dataview
TABLE WITHOUT ID
  file.link as "Tema",
  status as "Estado",
  choice(area, "✅", "❌ Falta") as "Área",
  choice(nivel-comprension, "✅", "❌ Falta") as "Nivel",
  choice(proxima-revision, "✅", "❌ Falta") as "Próxima revisión"
FROM ""
WHERE contains(list("tecnica", "nota_estudio", "captura_rapida"), tipo_nota)
  AND (status = "🔴 Por procesar" OR status = "por_procesar")
```

</details>

<br>

<details>
<summary><b>🔁 Notas Esperando Segunda Revisión</b></summary>
<br>

```dataview
TABLE WITHOUT ID
  file.link as "Tema",
  status as "Estado",
  area as "Área",
  nivel-comprension as "Nivel",
  proxima-revision as "📅 Revisar"
FROM ""
WHERE contains(list("tecnica", "nota_estudio", "captura_rapida"), tipo_nota)
  AND status
  AND status != "🔴 Por procesar"
  AND status != "por_procesar"
  AND status != "🎉 Completado / Archivado"
  AND status != "archivado"
  AND status != "completado"
  AND proxima-revision
SORT proxima-revision ASC
```

</details>

---

<div style="text-align: center; color: var(--text-muted); font-size: 0.8rem; padding: 16px 0;">
  Cultiva tu conocimiento día a día • InnerLevel & Segundo Cerebro 🧠✨
</div>
