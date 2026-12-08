# Esame di Laboratorio di Meccanica e Termodinamica - Fisica - Unibo
## Analisi Esperimento: Costante di Gravitazione Universale (G) 

Questa repository contiene gli strumenti per l'analisi dei dati relativi all'esperimento sulla misura della costante di gravitazione universale $G$.

### Contenuto
- `gravity_auto_init.C`: Macro ROOT per l'elaborazione e l'analisi automatica dei dati.
- File di dati (`gravity1.dat` e `gravity2.dat`): Dataset raccolti durante l'esperimento.

### Istruzioni per l'uso

Per analizzare un set di dati specifico utilizzando la macro ROOT, è necessario configurare il nome del file all'interno del codice:

1. Apri il file `gravity_auto_init.C` con un editor di testo.
2. Vai alla **riga 142**.
3. Sostituisci la stringa predefinita con il nome del tuo file di dati:

```cpp
void gravity_auto_init(const char *filename="NOME_DEL_TUO_FILE.dat")
