# Pubblicazione su GitHub

È consigliato un repository privato.

## Metodo grafico

1. Creare un nuovo repository privato su GitHub.
2. Estrarre il pacchetto in una cartella locale.
3. Aprire GitHub Desktop.
4. Scegliere `Add existing repository` oppure creare il repository dalla cartella.
5. Eseguire il primo commit.
6. Pubblicare il repository come privato.

## Metodo PowerShell

Eseguire ogni comando separatamente. Ogni comando seguente è già su una sola riga.

```powershell
Set-Location "C:\PERCORSO\time-rift-github-kit"
```

```powershell
git init
```

```powershell
git add .
```

```powershell
git commit -m "Initialize Time Rift project memory"
```

Dopo aver creato il repository privato su GitHub:

```powershell
git branch -M main
```

```powershell
git remote add origin "URL_DEL_REPOSITORY_GITHUB"
```

```powershell
git push -u origin main
```

## Aggiornamenti successivi

```powershell
git add .; git commit -m "Update Time Rift project memory"; git push
```

Prima del push controllare che non siano stati aggiunti backup, build locali, credenziali o file proprietari che non si desidera conservare online.

