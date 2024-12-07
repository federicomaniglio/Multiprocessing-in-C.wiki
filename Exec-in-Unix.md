La funzione `exec` in Unix è una chiamata di sistema utilizzata per sostituire il processo corrente con un nuovo programma. È parte della libreria standard `unistd.h` e consente di caricare un eseguibile in memoria, mantenendo invariati il PID e alcune risorse del processo. Questo è essenziale per creare nuovi contesti di esecuzione in shell, script o applicazioni.

Quando una funzione `exec` ha successo, il codice dopo la sua chiamata non viene eseguito. In caso di fallimento, restituisce `-1` e imposta `errno`.

---

### Varianti della funzione `exec`

Le diverse funzioni `exec` forniscono vari modi per passare argomenti e variabili d'ambiente. Ecco una panoramica:

| **Funzione** | **Descrizione**                                                                                     |
|--------------|-----------------------------------------------------------------------------------------------------|
| `execl`      | Passa l'elenco degli argomenti come parametri separati.                                              |
| `execv`      | Passa gli argomenti come array di stringhe.                                                         |
| `execlp`     | Come `execl`, ma cerca il programma nel `PATH` di sistema.                                          |
| `execvp`     | Come `execv`, ma cerca il programma nel `PATH` di sistema.                                          |
| `execle`     | Come `execl`, ma permette di specificare un ambiente personalizzato.                                |
| `execve`     | Variante più flessibile, accetta array di argomenti e un array di stringhe per definire l'ambiente. |

---

### Comportamento della funzione

- **Sostituzione del processo**: Una volta invocata, la funzione `exec` carica un nuovo programma, rimpiazzando quello corrente. Mantiene il PID ma rilascia la memoria del vecchio programma.
- **Errori**: Se la funzione fallisce, il valore di ritorno è `-1` e `errno` fornisce dettagli sull'errore (ad esempio, file non trovato o permesso negato).

---

### Esempio di utilizzo

Per eseguire un comando `ls` con `execlp`:

```c
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>

int main() {
    printf("Eseguo il comando ls...\n");

    if (execlp("ls", "ls", "-l", NULL) == -1) {
        perror("Errore durante exec");
        return EXIT_FAILURE;
    }

    // Questo codice non sarà eseguito se exec ha successo
    return EXIT_SUCCESS;
}
```

---

### Utilità della funzione `exec`

`exec` è ampiamente utilizzata in:

1. **Shell e interpreti di comandi**: Esegue programmi richiesti dall'utente.
2. **Applicazioni server**: Per avviare nuovi processi con compiti specifici.
3. **Script e automazione**: Rimpiazza il contesto di esecuzione senza creare nuovi processi.

---


### E su Windows?

Su Cygwin, che emula un ambiente Unix su Windows, puoi usare la funzione exec per eseguire comandi come su un sistema Linux. Ad esempio, se vuoi usare ls (che non è nativo su Windows), Cygwin fornisce il comando ls tramite il suo ambiente emulato. Quindi il codice non cambia!