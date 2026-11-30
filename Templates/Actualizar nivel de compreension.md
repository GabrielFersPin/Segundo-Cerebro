<%*
const file = tp.config?.target_file || app.workspace?.getActiveFile?.();
if (!file) {
    new Notice("⚠️ No hay ninguna nota activa abierta.");
    return "";
}

// Evitar ejecutar el template sobre la propia plantilla o notas dentro de Templates
if (file.path?.startsWith("Templates/") || file.extension !== "md") {
    new Notice("⚠️ Abre primero la nota de estudio que deseas actualizar (no ejecutes la plantilla dentro de Templates).");
    return "";
}

const fm = app.metadataCache.getFileCache(file)?.frontmatter || {};

// 1. Seleccionar Nuevo Nivel de Comprensión (Texto limpio sin emojis)
const nuevoNivel = await tp.system.suggester(
    [
        "1. Duda (No entiendo el concepto)",
        "2. Parcial (Entiendo parcialmente)",
        "3. Bien (Entiendo bien)",
        "4. Dominado (Domino el concepto)",
        "5. Experto (Puedo enseñarlo)",
        "Completado / Archivado (No necesita más revisión)"
    ],
    [
        "duda",
        "parcial",
        "bien",
        "dominado",
        "experto",
        "completado"
    ]
);

if (!nuevoNivel) return "";

// 2. Seleccionar Días para Próxima Revisión
let dias = 7;
if (nuevoNivel !== "completado") {
    const diasOpcion = await tp.system.suggester(
        ["1 día", "3 días", "7 días", "14 días", "30 días", "Personalizado"],
        [1, 3, 7, 14, 30, "custom"]
    );

    if (diasOpcion === "custom") {
        const customPrompt = await tp.system.prompt("Días hasta próxima revisión:", "7");
        dias = customPrompt ? parseInt(customPrompt) || 7 : 7;
    } else if (diasOpcion) {
        dias = diasOpcion;
    } else {
        dias = 7;
    }
}

// 3. Unificar Tiempo de Repaso (tiempo-repaso)
let tiempoRepaso = fm["tiempo-repaso"] || fm["tiempo-estimado"] || null;
if (!tiempoRepaso) {
    tiempoRepaso = await tp.system.suggester(
        ["5 min (repaso rápido)", "15 min (repaso estándar)", "30 min (repaso profundo)", "1 hora (estudio intensivo)"],
        ["5min", "15min", "30min", "1h"]
    ) || "15min";
}

// 4. Actualizar Frontmatter y Limpiar Metadatos Obsoletos
await app.fileManager.processFrontMatter(file, (frontmatter) => {
    // A. Estado y Comprensión
    if (nuevoNivel === "completado") {
        frontmatter["nivel-comprension"] = "dominado";
        frontmatter["proxima-revision"] = "";
        frontmatter.status = "archivado";
    } else {
        frontmatter["nivel-comprension"] = nuevoNivel;
        frontmatter["proxima-revision"] = tp.date.now("YYYY-MM-DD", dias);
        if (nuevoNivel === "dominado" || nuevoNivel === "experto") {
            frontmatter.status = "maduro";
        } else if (nuevoNivel === "bien") {
            frontmatter.status = "creciendo";
        } else {
            frontmatter.status = "semilla";
        }
    }

    // B. Tiempo de repaso compatible con innerlevel-sync
    if (tiempoRepaso) {
        frontmatter["tiempo-repaso"] = tiempoRepaso;
    }

    frontmatter.modified = tp.date.now("YYYY-MM-DD");

    // C. Purgar campos redundantes u obsoletos
    delete frontmatter["tiempo-estimado"];
    delete frontmatter["intervalo-dias"];
    delete frontmatter["cards-deck"];
    delete frontmatter["resultado-repaso"];
    delete frontmatter["veces-revisado"];
    delete frontmatter["ultima-revision"];
});

// 5. Notificación informativa
let mensaje;
if (nuevoNivel === "completado") {
    mensaje = "Nota marcada como completada y archivada.";
} else {
    mensaje = `Nivel actualizado a "${nuevoNivel}".\nPróxima revisión: ${tp.date.now("YYYY-MM-DD", dias)}\nTiempo: ${tiempoRepaso}`;
    if (nuevoNivel === "duda" || nuevoNivel === "parcial") {
        mensaje += "\n\nSección de mejora lista para resolver dudas.";
    }
}
new Notice(mensaje);

// 6. Añadir sección de Plan de Mejora si hay dudas o comprensión parcial
if (nuevoNivel === "duda" || nuevoNivel === "parcial") {
    const headerRegex = /##\s*(?:🚧\s*)?Plan de Mejora/i;
    const editor = app.workspace?.activeEditor?.editor;

    if (editor) {
        const content = editor.getValue();
        const matchHeader = headerRegex.exec(content);
        if (!matchHeader) {
            const planDeMejora = `\n\n---\n\n## Plan de Mejora / Tareas Pendientes\n\nDefine las tareas que te ayudarán a subir tu \`nivel-comprension\` en la próxima revisión:\n\n- [ ] Aclarar concepto principal (#mejora-concepto)\n- [ ] Implementar ejercicio práctico (#mejora-practica)\n- [ ] Diseñar analogía o diagrama (#mejora-analogia)\n`;
            const lastLine = editor.lastLine();
            const lastLineLen = (editor.getLine(lastLine) || "").length;
            editor.replaceRange(planDeMejora, { line: lastLine, ch: lastLineLen });
            editor.setCursor({ line: lastLine + 4, ch: 0 });
        } else {
            editor.setCursor(editor.offsetToPos(matchHeader.index));
        }
    } else {
        let fileContent = await app.vault.read(file);
        if (!headerRegex.test(fileContent)) {
            const planDeMejora = `\n\n---\n\n## Plan de Mejora / Tareas Pendientes\n\nDefine las tareas que te ayudarán a subir tu \`nivel-comprension\` en la próxima revisión:\n\n- [ ] Aclarar concepto principal (#mejora-concepto)\n- [ ] Implementar ejercicio práctico (#mejora-practica)\n- [ ] Diseñar analogía o diagrama (#mejora-analogia)\n`;
            fileContent += planDeMejora;
            await app.vault.modify(file, fileContent);
        }
    }
}

return "";
_%>