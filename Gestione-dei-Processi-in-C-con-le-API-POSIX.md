## Indice dei Contenuti

1. [Introduzione allo Standard POSIX e alle API](#introduzione-allo-standard-posix-e-alle-api)
2. [Creazione e Controllo dei Processi in C tramite le API POSIX](#creazione-e-controllo-dei-processi-in-c-tramite-le-api-posix)  
    1. [Creazione di Processi con `fork()`](#creazione-di-processi-con-fork)  
    2. [Esecuzione di Nuovi Programmi con `exec()`](#esecuzione-di-nuovi-programmi-con-exec)  
    3. [Sincronizzazione dei Processi con `wait()` e `waitpid()`](#sincronizzazione-dei-processi-con-wait-e-waitpid)  
    4. [Terminazione di Processi con `exit()`](#terminazione-di-processi-con-exit)  
3. [Esempi di Codice per la Gestione dei Processi](#esempi-di-codice-per-la-gestione-dei-processi)
4. [Conclusioni](#conclusioni)

<br><br><br>
---



## Introduzione allo Standard POSIX e alle API

### **Cosa è POSIX?**

POSIX (Portable Operating System Interface for uniX) è una serie di standard sviluppati dall’IEEE per garantire la compatibilità tra i sistemi operativi simili a Unix. Questo standard definisce un insieme di API (Application Programming Interface) comuni e uniformi che facilitano lo sviluppo di software portabile. 

Le API POSIX definiscono il comportamento e le interfacce di programmazione per numerosi aspetti di sistema, tra cui:

- La gestione dei file e delle directory.
- La gestione e sincronizzazione dei thread.
- La gestione dei segnali e delle comunicazioni inter-processo.
- La **creazione e gestione dei processi**, che approfondiremo in questa pagina.

### **POSIX e Gestione dei Processi**

Le API POSIX forniscono una serie di interfacce standard per creare, controllare e terminare i processi. Queste API sono fondamentali per i programmatori di sistema e vengono utilizzate per scrivere programmi che gestiscono attività in parallelo, come server, processi in background e applicazioni multitasking.



<br><br><br>



## Creazione e Controllo dei Processi in C tramite le API POSIX

In linguaggio C, le API POSIX offrono diversi strumenti per la gestione dei processi. Le principali funzioni che ci permettono di **creare**, **controllare** e **terminare** i processi sono le seguenti:



<br><br><br>



### **Creazione di Processi con `fork()`**

La funzione `fork()` è il cuore della creazione dei processi in un sistema POSIX. Essa permette di generare un nuovo processo, detto **figlio**, che è una copia quasi identica del processo **padre**.

- **Cosa fa `fork()`**: Crea un processo figlio duplicando il processo chiamante. Il figlio ha un proprio PID (Process ID) univoco, mentre il padre continua a eseguire il suo codice.
- **Comportamento dopo `fork()`**: Entrambi i processi, padre e figlio, continuano l'esecuzione del codice subito dopo la chiamata a `fork()`, ma il valore di ritorno è diverso:
  - Nel **processo figlio**, `fork()` restituisce `0`.
  - Nel **processo padre**, `fork()` restituisce il PID del figlio.
- **Utilità di `fork()`**: Questo permette di creare un nuovo processo che può eseguire un compito diverso, ad esempio, un processo figlio che esegue un altro programma o che opera in parallelo con il padre.

```c
pid_t pid = fork();
if (pid == 0) {
    // Codice eseguito dal processo figlio
} else if (pid > 0) {
    // Codice eseguito dal processo padre
} else {
    // Errore nella creazione del processo
}
```



<br><br><br>



### **Esecuzione di Nuovi Programmi con `exec()`**

Una volta che il processo figlio è stato creato con `fork()`, possiamo usare `exec()` per far eseguire al figlio un programma diverso. La famiglia di funzioni `exec()` sostituisce l'immagine del processo corrente con un nuovo programma, permettendo l'esecuzione di comandi o applicazioni esterne.

- **Funzione `exec()`**: Quando viene chiamata, `exec()` sostituisce il codice del processo corrente (figlio) con un nuovo programma, lasciando invariato l’ambiente di esecuzione.
- **Comportamento**: Se `exec()` ha successo, il processo figlio esegue il nuovo programma e il codice originale non viene più eseguito. In caso di errore, `exec()` restituirà un valore negativo.

Esempio di utilizzo con `execl()` per eseguire il comando `ls`:

```c
execl("/bin/ls", "ls", "-l", NULL);
```



<br><br><br>



### **Sincronizzazione dei Processi con `wait()` e `waitpid()`**

Quando il processo padre crea un figlio, può decidere di **attendere** che il figlio termini la sua esecuzione prima di proseguire. Le funzioni `wait()` e `waitpid()` sono usate per sincronizzare il processo padre con il figlio.

- **Funzione `wait()`**: Questa funzione fa sì che il processo padre attenda la terminazione di uno dei suoi figli. Se ci sono più figli, il padre può ricevere il PID di uno di essi.
- **Funzione `waitpid()`**: Permette un controllo più fine sul processo da aspettare, restituendo il PID specifico di un determinato processo figlio.
- **Valore di ritorno**: Entrambe le funzioni restituiscono il PID del processo che è terminato. Se si verifica un errore, viene restituito `-1`.

```c
int status;
pid_t child_pid = wait(&status);  // Attende la terminazione di un figlio
```



<br><br><br>



### **Terminazione di Processi con `exit()`**

La funzione `exit()` termina il processo corrente, liberando le risorse associate e restituendo un codice di uscita che può essere utilizzato dal processo padre per determinare lo stato di completamento.

- **Comportamento**: Dopo l'esecuzione di `exit()`, il processo termina e il sistema operativo recupera le risorse associate ad esso.
- **Codice di uscita**: Il parametro passato a `exit()` è un intero che rappresenta il codice di uscita del processo. Il valore `0` indica successo, mentre valori diversi da zero indicano errori.

```c
exit(0);  // Termina il processo corrente con successo
```



<br><br><br>



## Esempi di Codice per la Gestione dei Processi



<br><br><br>



### **1. Creazione di un Processo Figlio con `fork()`**

In questo esempio, il processo padre crea un figlio che esegue un'operazione diversa, mentre il padre continua a eseguire il suo codice.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main() {
    pid_t pid = fork();

    if (pid == 0) {
        // Questo è il processo figlio
        printf("Sono il processo figlio con PID %d\n", getpid());
        exit(0);
    } else if (pid > 0) {
        // Questo è il processo padre
        printf("Sono il processo padre con PID %d\n", getpid());
        wait(NULL);  // Attende la terminazione del figlio
        printf("Il processo figlio è terminato\n");
    } else {
        perror("fork fallito");
        exit(1);
    }

    return 0;
}
```



<br><br><br>



### **2. Esecuzione di un Nuovo Programma con `exec()`**

Il seguente esempio mostra come usare `fork()` per creare un processo figlio e farlo eseguire un programma esterno, come il comando `ls`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

int main() {
    pid_t pid = fork();

    if (pid == 0) {
        // Processo figlio esegue `ls -l`
        execl("/bin/ls", "ls", "-l", NULL);
        perror("exec fallito");  // Viene eseguito solo se exec fallisce
        exit(1);
    } else if (pid > 0) {
        wait(NULL);  // Attende che il figlio termini
        printf("Il processo figlio è terminato\n");
    } else {
        perror("fork fallito");
        exit(1);
    }

    return 0;
}
```



<br><br><br>



### **3. Sincronizzazione tra Padre e Figlio con `wait()`**

In questo esempio, il processo padre attende che il figlio termini prima di proseguire.

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
    pid_t pid = fork();

    if (pid == 0) {
        printf("

Processo figlio in esecuzione\n");
        sleep(2);  // Simula un'elaborazione
        printf("Processo figlio terminato\n");
        exit(0);
    } else if (pid > 0) {
        printf("Processo padre in attesa del figlio\n");
        wait(NULL);  // Attende che il figlio termini
        printf("Processo padre: il figlio è terminato\n");
    } else {
        perror("fork fallito");
        exit(1);
    }

    return 0;
}
```



<br><br><br>



## Conclusioni

Abbiamo esplorato le principali funzioni POSIX per la **gestione dei processi** in C, tra cui:

- **`fork()`**: per creare un nuovo processo.
- **`exec()`**: per sostituire il programma in esecuzione del processo figlio con un altro programma.
- **`wait()`** e **`waitpid()`**: per sincronizzare i processi padre e figlio.
- **`exit()`**: per terminare un processo e restituire un codice di stato.

Le API POSIX offrono strumenti fondamentali per scrivere software multitasking e gestire efficacemente il ciclo di vita dei processi, garantendo al contempo la portabilità su diversi sistemi Unix-like.

