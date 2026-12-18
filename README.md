(async () => {
  if (window.sentinelInCorso) {
    throw new Error("Attendi la fine del controllo");
  }

  const riga = window.sentinelRisultati?.find(
    r => r.sender > 2 || r.receiver > 2
  );
  if (!riga) throw new Error("Nessun risultato con almeno 3 eventi");

  const ruolo = riga.sender > 2 ? "senderid" : "receiverid";
  const config = window.sentinelConfig;
  const body = new URLSearchParams(config.body);
  const filtri = JSON.parse(body.get("filters"));

  for (const filtro of filtri) {
    const nome = String(filtro.name).trim().toLowerCase();
    if (nome === "senderid" || nome === "receiverid") {
      filtro.values = [nome === ruolo ? riga.codice : "*"];
    }
  }

  body.set("filters", JSON.stringify(filtri));

  const risposta = await fetch(
    "/SentinelWebDashboard/document/report/R_View_All",
    { ...config, body: body.toString() }
  );
  if (!risposta.ok) throw new Error("HTTP " + risposta.status);

  const dati = await risposta.json();
  window.sentinelDettaglio = dati;

  const doc = dati.documents[0];
  console.log("CODICE:", riga.codice, "RUOLO:", ruolo);
  console.log("TOTALE:", doc.noTotalResults);
  console.log("RIGHE RICEVUTE:", doc.rows?.length);
  console.log("PAGINAZIONE:", JSON.stringify(doc.pagination));

  console.table(
    (doc.header?.rows?.[0]?.cells || []).map((c, i) => ({
      colonna: i,
      nome: c.text
    }))
  );

  console.table(
    (doc.rows || []).slice(0, 5).map(r =>
      Object.fromEntries(
        (r.cells || []).map((c, i) => [i, c.text])
      )
    )
  );
})().catch(console.error);
