(async () => {
  const risultati = window.sentinelRisultati || [];
  const casi = risultati.flatMap(r => [
    { codice: r.codice, ruolo: "senderid", totale: r.sender },
    { codice: r.codice, ruolo: "receiverid", totale: r.receiver }
  ]).filter(r => Number.isInteger(r.totale) && r.totale > 2);

  const caso = casi.sort((a, b) => b.totale - a.totale)[0];
  if (!caso) throw new Error("Risultati non disponibili");

  const config = window.sentinelConfig;
  const body = new URLSearchParams(config.body);
  const filtri = JSON.parse(body.get("filters"));

  for (const f of filtri) {
    const nome = String(f.name).trim().toLowerCase();
    if (nome === "senderid" || nome === "receiverid") {
      f.values = [nome === caso.ruolo ? caso.codice : "*"];
    }
  }

  body.set("filters", JSON.stringify(filtri));

  const
