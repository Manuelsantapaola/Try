(async () => {
  // INSERISCI QUI I CODICI, UNO PER RIGA
  const elenco = `
MFA4G5HP
`;

  if (window.sentinelInCorso) {
    throw new Error("Un controllo è già in corso");
  }

  const config = window.sentinelConfig;
  if (!config?.body) {
    throw new Error("Configurazione mancante: ripeti il primo passaggio");
  }

  const codici = [...new Set(
    elenco.trim().split(/\s+/).filter(Boolean)
  )];

  if (!codici.length) throw new Error("Elenco codici vuoto");

  const base = new URLSearchParams(config.body);
  const filtriBase = JSON.parse(base.get("filters"));
  const normalizza = nome => String(nome).trim().toLowerCase();

  for (const nome of ["senderid", "receiverid"]) {
    if (filtriBase.filter(f => normalizza(f.name) === nome).length !== 1) {
      throw new Error("Filtro mancante o ambiguo: " + nome);
    }
  }

  const risultati = [];
  window.sentinelRisultati = risultati;
  window.sentinelInCorso = true;

  const pausa = () => new Promise(r => setTimeout(r, 1000));

  async function conta(codice, ruolo) {
    const filtri = JSON.parse(JSON.stringify(filtriBase));

    for (const filtro of filtri) {
      const nome = normalizza(filtro.name);
      if (nome === "senderid" || nome === "receiverid") {
        filtro.values = [nome === ruolo ? codice : "*"];
      }
    }

    const body = new URLSearchParams(base);
    body.set("filters", JSON.stringify(filtri));

    const risposta = await fetch(
      "/SentinelWebDashboard/document/report/R_View_All",
      {
        ...config,
        body: body.toString(),
        signal: AbortSignal.timeout(60000)
      }
    );

    if (!risposta.ok) {
      throw new Error("HTTP " + risposta.status);
    }

    const dati = await risposta.json();
    const totale = dati?.documents?.[0]?.noTotalResults;

    if (!Number.isInteger(totale) || totale < 0) {
      throw new Error("Conteggio non valido: controllare risposta/sessione");
    }

    return totale;
  }

  try {
    for (const [indice, codice] of codici.entries()) {
      const riga = {
        codice,
        sender: "",
        receiver: "",
        sender_piu_di_2: "",
        receiver_piu_di_2: "",
        stato: "INCOMPLETO"
      };
      risultati.push(riga);

      console.log(`[${indice + 1}/${codici.length}] ${codice}`);

      try {
        riga.sender = await conta(codice, "senderid");
        riga.sender_piu_di_2 = riga.sender > 2 ? "SI" : "NO";
        await pausa();

        riga.receiver = await conta(codice, "receiverid");
        riga.receiver_piu_di_2 = riga.receiver > 2 ? "SI" : "NO";
        riga.stato = "OK";

        console.log(codice, "Sender:", riga.sender,
                    "Receiver:", riga.receiver);
        await pausa();
      } catch (errore) {
        riga.stato = "ERRORE: " + errore.message;
        throw errore;
      }
    }
  } catch (errore) {
    console.error("Controllo interrotto:", errore);
  } finally {
    window.sentinelInCorso = false;
    console.table(risultati);

    const colonne = [
      "codice", "sender", "receiver",
      "sender_piu_di_2", "receiver_piu_di_2", "stato"
    ];

    const cella = valore =>
      '"' + String(valore ?? "").replace(/"/g, '""') + '"';

    const csv = [
      colonne.join(";"),
      ...risultati.map(r => colonne.map(c => cella(r[c])).join(";"))
    ].join("\r\n");

    const url = URL.createObjectURL(
      new Blob(["\uFEFF" + csv], { type: "text/csv;charset=utf-8" })
    );

    const link = document.createElement("a");
    link.href = url;
    link.download = "controllo_sender_receiver.csv";
    link.click();
    setTimeout(() => URL.revokeObjectURL(url), 30000);

    console.log(
      `Completati ${risultati.filter(r => r.stato === "OK").length}` +
      ` su ${codici.length} codici. CSV generato.`
    );
  }
})().catch(console.error);
