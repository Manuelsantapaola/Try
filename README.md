
(async () => {
  const config = window.sentinelConfig;
  if (!config?.body) {
    throw new Error("Configurazione sentinelConfig non trovata");
  }

  const risposta = await fetch(
    "/SentinelWebDashboard/document/report/R_View_All",
    config
  );

  if (!risposta.ok) {
    throw new Error("Errore HTTP " + risposta.status);
  }

  const dati = await risposta.json();
  const conteggi = [];

  function cerca(valore, percorso = "") {
    if (!valore || typeof valore !== "object") return;

    for (const [chiave, contenuto] of Object.entries(valore)) {
      const posizione = percorso + "." + chiave;

      if (chiave === "noTotalResults") {
        conteggi.push({
          percorso: posizione,
          eventi: contenuto
        });
      }

      cerca(contenuto, posizione);
    }
  }

  cerca(dati);
  console.table(conteggi);

  if (!conteggi.length) {
    console.log("Conteggio non trovato nella risposta", dati);
  }
})().catch(console.error);
