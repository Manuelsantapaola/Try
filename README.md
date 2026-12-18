(() => {
  const input = document.createElement("input");
  input.type = "file";
  input.accept = ".csv";

  input.onchange = async () => {
    try {
      const file = input.files[0];
      if (!file) return;

      const testo = (await file.text()).replace(/^\uFEFF/, "");
      const separa = riga =>
        riga.split(/;(?=(?:[^"]*"[^"]*")*[^"]*$)/)
          .map(c => c.replace(/^"|"$/g, "").replace(/""/g, '"'));

      const righe = testo.trim().split(/\r?\n/);
      const colonne = separa(righe.shift());

      if (!["codice", "sender", "receiver"].every(c => colonne.includes(c))) {
        throw new Error("Il file non è il CSV del controllo");
      }

      const risultati = righe.filter(r => r.trim()).map(r => {
        const valori = separa(r);
        const voce = Object.fromEntries(
          colonne.map((c, i) => [c, valori[i] ?? ""])
        );
        for (const campo of ["sender", "receiver"]) {
          if (voce[campo] !== "") voce[campo] = Number(voce[campo]);
        }
        return voce;
      });

      window.sentinelRisultati = risultati;
      console.log("Codici recuperati:", risultati.length);
      console.log(
        "Configurazione presente:",
        Boolean(window.sentinelConfig?.body)
      );
    } catch (errore) {
      console.error(errore);
    }
  };

  input.click();
})();
