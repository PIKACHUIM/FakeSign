# Principi tecnici

## Idea centrale

La logica centrale della verifica della firma dei driver in Windows è: **una firma è valida se l'orario di firma rientra nel periodo di validità del certificato.**

Configurando un server timestamp auto-ospitato possiamo restituire risposte timestamp con un orario arbitrario, facendo apparire la firma come apposta durante il periodo di validità del certificato.

![Schema del principio](https://github.com/PIKACHUIM/FakeSign/raw/main/Pictures/20230425160222.jpg)

## Protocolli timestamp

### RFC 3161

Protocollo timestamp standard, richiamato da signtool con il parametro `/tr`:

1. Il client invia `TimeStampRequest` (contenente l'hash del file)
2. Il server genera `TSTInfo` (contenente orario, numero di serie, ecc.)
3. Viene confezionato e firmato con CMS SignedData
4. Viene restituito `TimeStampResponse`

### Authenticode

Vecchio protocollo timestamp di Microsoft, richiamato da signtool con il parametro `/t`:

1. Il client invia i dati di firma codificati in Base64
2. Il server estrae il contenuto della firma
3. Genera un CMS SignedData contenente l'orario di firma
4. Restituisce una risposta codificata in Base64

## Requisiti per il TSA auto-ospitato

1. **Certificato TSA**: deve contenere l'utilizzo esteso della chiave (EKU) per il timestamping
2. **CRL/OCSP**: il certificato deve avere indirizzi validi per la verifica di revoca
3. **Algoritmi di firma**: supportare almeno SHA-1 e SHA-256

## Perché è possibile aggirare la verifica

I certificati EV con firma incrociata emessi da Microsoft prima del luglio 2019 hanno la capacità di firmare direttamente i driver. Fintanto che il timestamp indica che la firma è stata apposta nel periodo di validità del certificato, Windows accetterà la firma.

::: danger Attenzione
Questa tecnica è destinata esclusivamente alla ricerca sulla sicurezza e al debug dello sviluppo di driver e non deve essere utilizzata per scopi illegali.
:::
