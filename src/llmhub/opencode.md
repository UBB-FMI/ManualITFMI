# LLMHub cu OpenCode pe Windows

Pentru a folosi modelele facultatii in OpenCode pe Windows, aveti nevoie de un cont Microsoft institutional si de fisierul de configuratie pe care il descarcati din LLMHub.

## Autentificarea in LLMHub

<p>
	<center>
		<img src="assets/autentificare.webp" alt="Autentificarea in LLMHub cu un cont Microsoft institutional"/>
	</center>
</p>

Accesati [LLMHub](https://www.cs.ubbcluj.ro/apps/llmhub) si apasati pe `Login with Microsoft`. Daca apare lista `Pick an account`, selectati contul institutional. Daca acesta nu se afla in lista, folositi `Use another account`. Dupa autentificare se deschide pagina principala LLMHub.

## Descarcarea configuratiei OpenCode

<p>
	<center>
		<img src="assets/configuratie.webp" alt="Crearea unei chei valabile 365 de zile si descarcarea fisierului opencode.json"/>
	</center>
</p>

Din meniul din stanga, selectati `Connect a client`. In sectiunea `Client configuration`, alegeti `OpenCode`, apoi `Include API key`.

In fereastra care se deschide, introduceti un nume pentru cheie in campul `Key name`. La `Expires after (days)`, introduceti `365` si apasati pe `Create key`. Folositi apoi butonul `Download configuration` pentru a descarca fisierul `opencode.json`.

> **Atentie:** Fisierul `opencode.json` contine cheia dvs. de acces. Nu il trimiteti altor persoane.

## Descarcarea aplicatiei

<p>
	<center>
		<img src="assets/descarcare.webp" alt="Descarcarea OpenCode pentru Windows si pastrarea instalatorului in Microsoft Edge"/>
	</center>
</p>

Accesati [pagina de descarcare OpenCode](https://opencode.ai/download). In sectiunea **Desktop**, apasati pe `Download for Windows`.

Daca Microsoft Edge va anunta ca fisierul nu este descarcat frecvent, verificati ca l-ati descarcat de pe `opencode.ai`. In lista `Downloads`, apasati pe cele trei puncte din dreptul instalatorului si alegeti `Keep`. In fereastra de confirmare, apasati pe **sageata de langa** `Delete` si selectati `Keep anyway`, asa cum este indicat in imagine.

> In alte browsere, mesajul de confirmare poate fi diferit sau poate lipsi.

## Instalarea si prima pornire

<p>
	<center>
		<img src="assets/instalare.webp" alt="Deschiderea instalatorului, progresul instalarii si prima fereastra OpenCode"/>
	</center>
</p>

In lista de descarcari, apasati pe `Open file` in dreptul instalatorului (`opencode-desktop-win-x64.exe` in exemplu). Instalarea poate porni in fundal. Asteptati sa se incheie `OpenCode Setup`. Daca aplicatia nu se deschide automat, porniti OpenCode din meniul `Start`.

> **Important:** Porniti OpenCode cel putin o data inainte de a cauta folderul de configuratie. Aplicatia creeaza `%USERPROFILE%\.config\opencode` la prima pornire. Cand apare campul pentru mesaj, puteti trece la copierea fisierului `opencode.json`.

## Copierea fisierului de configuratie

<p>
	<center>
		<img src="assets/copiere.webp" alt="Copierea fisierului opencode.json din Downloads in folderul .config\opencode al utilizatorului"/>
	</center>
</p>

In **File Explorer**, deschideti `C:\Users` si alegeti folderul utilizatorului cu care sunteti conectat (`PC` in imagine). Deschideti pe rand folderele `.config` si `opencode`.

> Puteti ajunge direct in acest folder introducand `%USERPROFILE%\.config\opencode` in bara de adrese din **File Explorer**. Apasati apoi `Enter`.

Intr-o a doua fereastra, deschideti `Downloads`. Selectati fisierul `opencode.json` si copiati-l cu `Ctrl+C`. Reveniti in folderul `opencode` si apasati `Ctrl+V`. Daca exista deja un fisier cu acelasi nume, pastrati o copie a configuratiei existente inainte de a o inlocui.

## Verificarea conexiunii

<p>
	<center>
		<img src="assets/verificare.webp" alt="Modelul UBB-FMI LLMHub afisat sub campul de mesaj si raspunsul la intrebarea de proba"/>
	</center>
</p>

Reveniti in OpenCode. Sub campul de mesaj puteti vedea modelul activ. In imagine este deja selectat `UBB-FMI LLMHub / Qwen3.8 Flash Next IQ3_S`. Daca apare alt furnizor, apasati pe numele modelului si alegeti unul de la **UBB-FMI LLMHub**.

Pentru a verifica daca functioneaza conexiunea, scrieti un mesaj scurt, de exemplu "Salut, vezi ce scriu?", si apasati `Enter`. Raspunsul modelului apare sub intrebare.
