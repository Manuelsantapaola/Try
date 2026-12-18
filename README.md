(async () => {
  const casi = window.sentinelRisultati.flatMap(r => [
    { codice: r.codice, ruolo: "senderid", totale: r.sender },
    { codice: r.codice, ruolo: "receiverid", totale: r.receiver }
  ]).filter(r => Number.isInteger(r.totale) && r.totale > 2);

  const caso = casi.sort((a, b) => b.totale - a.totale)[0];
  if (!caso) throw new Error("Nessun caso con almeno 3 eventi");

  const config = window.sentinelConfig;
  const body = new URLSearchParams(config.body);
  const filtri = JSON.parse(body.get("filters"));

  for (const filtro of filtri) {
    const nome = String(filtro.name).trim().toLowerCase();
    if (nome === "senderid" || nome === "receiverid") {
      filtro.values = [nome === caso.ruolo ? caso.codice : "*"];
    }
  }

  body.set("filters", JSON.stringify(filtri));

  const risposta = await fetch(
    "/SentinelWebDashboard/document/report/R_View_All",
    {
      ...config,
      body: body.toString(),
      signal: AbortSignal.timeout(60000)
    }
  );

  if (!risposta.ok) throw new Error("HTTP " + risposta.status);

  const dati = await risposta.json();
  window.sentinelDettaglioGrande = dati;

  if (dati.error) throw new Error(dati.error);

  const doc = dati.documents?.[0];
  if (!doc) {
    console.log("Risposta inattesa:", dati);
    return;
  }

  console.log("CASO:", JSON.stringify(caso));
  console.log("TOTALE:", doc.noTotalResults);
  console.log("RIGHE RICEVUTE:", doc.rows?.length);
  console.log("PAGINAZIONE:", JSON.stringify(doc.pagination));
})().catch(console.error);
