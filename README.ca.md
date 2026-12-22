> 🌐 **Languages:** [English](README.md) · **Català**

# University-AI-Agents

Arquitectura d’un ecosistema docent multi-agent de **Grok Bot** per a tallers intensius universitaris i d’escola de negocis, il·lustrat amb un format de Google Ads de 5 sessions.

> Aquest repositori documenta *com s’arquitectura i s’opera l’ecosistema docent multi-agent*. No conté dades d’alumnat, qualificacions, identificadors de compte, credencials ni documents interns de cap universitat.

---

## 1. Què és aquest repositori i quin problema resol

El professorat universitari dedica una part gran de cada edició a burocràcia acadèmica i a operacions repetitives: actualitzar diapositives quan canvia la interfície d’una plataforma, exportar paquets per a l’alumnat, publicar materials sense inundar l’LMS, preparar comptes de pràctiques, creuar notes d’aula amb entregues i evidència tècnica, traspassar qualificacions i tancar el curs amb coordinació acadèmica.

Aquest repositori descriu un ecosistema docent multi-agent que absorbeix aquesta càrrega operativa perquè el professorat es pugui centrar en la docència. El professor dirigeix el sistema. Els agents de Grok Bot preparen, verifiquen i esperen. Res d’acadèmic, comunicatiu o facturable surt del circuit sense l’aprovació explícita del professor.

L’arquitectura és independent de la institució. Serveix per a qualsevol universitat o escola de negocis que imparteixi tallers pràctics intensius — per exemple un taller universitari de Google Ads de 5 sessions — sense dependre dels procediments interns d’un centre concret.

---

## 2. Arquitectura de l’ecosistema

L’ecosistema s’organitza en **quatre pilars funcionals sense solapament**. Cada pilar té una feina acotada. Les plataformes compartides (Google Workspace, Moodle, Google Ads) les fa servir més d’un pilar, però cada capacitat viu en un sol lloc.

| Pilar | Què fa | Estat |
|---|---|---|
| **1. Entorn de pràctiques de Google Ads i auditoria tècnica** | Crea un compte gestor de prova de Google Ads (MCC) i **9 subcomptes de pràctiques d’equip** perquè els equips d’alumnes experimentin amb configuracions reals de campanya i zero despesa publicitària. Audita en només lectura les configuracions dels comptes contra els paràmetres d’avaluació definits pel professor. | Actiu |
| **2. Renovació del temari (2026) i publicació silenciosa a l’LMS** | Manté la presentació màster de Google Slides alineada amb els canvis d’interfície i de campanya de 2026. Afegeix notes del ponent amb documentació oficial, captures reals de la interfície en només lectura i verificació visual obligatòria del render. Exporta paquets per sessió sense notes del ponent, genera enunciats en PDF net i puja els materials a Moodle amb les notificacions desactivades i sense publicacions al fòrum. | Actiu |
| **3. Calibratge multimodal de l’avaluació i tancament administratiu** | Contrasta les notes en directe del professor a l’aula, les entregues en PDF de l’alumnat i les auditories tècniques de només lectura de Google Ads. Proposa notes calibrades i retroalimentació constructiva personalitzada. Després de l’aprovació explícita del professor, escriu fórmules verificades al full de càlcul mestre, introdueix notes, retroalimentació i assistència al llibre de qualificacions de Moodle (verificat després de recarregar la pàgina) i prepara esborranys editables de correu de tancament per a coordinació acadèmica. | Actiu |
| **4. Producció audiovisual i pipeline d’R+D** | Converteix les notes del professor en vídeos formatius revisats mitjançant un pipeline local-first: `Qwen3-TTS`, preprocessament fonètic, control de qualitat amb `faster-whisper`, normalització a `-14 LUFS`, làmines didàctiques, lip-sync selectiu de l’avatar, muntatge `FFmpeg` a 25 fps exactes, subtítols SRT i pujada oculta a YouTube. Una capa de perfil de marca (`Base Comuna - Veu i Vídeo`) fa reutilitzable el motor entre cursos i la marca personal. | Actiu |

### Esquema general

La direcció humana queda per damunt de les quatre capes de Grok Bot. Les capes operen les plataformes docents. Els esborranys, les propostes i els resultats de verificació tornen al professor.

```mermaid
flowchart TD
    P["Professor<br/>direcció humana i aprovació final"]

    subgraph GB["Grok Bot · capes docents multi-agent"]
        A1["Pilar 1<br/>Entorn de pràctiques de Google Ads<br/>i auditoria tècnica"]
        A2["Pilar 2<br/>Renovació del temari 2026<br/>i publicació silenciosa a l'LMS"]
        A3["Pilar 3<br/>Calibratge multimodal de l'avaluació<br/>i tancament administratiu"]
        A4["Pilar 4<br/>Producció audiovisual<br/>i pipeline d'R+D"]
    end

    subgraph T["Eines i plataformes"]
        ADS[("Google Ads MCC<br/>més 9 subcomptes de pràctiques")]
        GW[("Google Workspace")]
        LMS[("Moodle LMS")]
        AV[("Pipeline local de veu i vídeo")]
        YT[("YouTube")]
    end

    P --> GB
    A1 --> ADS
    A2 --> GW
    A2 --> LMS
    A2 -.-> ADS
    A3 --> GW
    A3 --> LMS
    A3 -.-> ADS
    A4 --> AV
    A4 --> YT
    A4 -.-> ADS
    GB -->|"esborranys, propostes i verificació"| P
```

El pilar 1 és el propietari de l’entorn de pràctiques i de l’auditoria tècnica. Els pilars 2, 3 i 4 consumeixen aquest entorn només com a font de només lectura: captures en directe per al temari, evidència de campanyes per a l’avaluació i captures netes dels comptes de pràctiques per als vídeos formatius.

---

## 3. Fluxos operatius principals

### Flux 1. Renovació del temari, control visual i publicació silenciosa a l’LMS

El professor demana un canvi de contingut, un ajust de format o els materials d’una sessió. La capa de temari llegeix la presentació màster en directe perquè es conservi qualsevol edició manual del professor. Quan la interfície de Google Ads s’ha mogut, fa captures reals de l’entorn de pràctiques en mode estrictament de lectura i redacta les notes del ponent a partir de documentació oficial. Tot seguit actualitza la presentació màster, exporta els paquets per sessió sense notes del ponent i genera enunciats en PDF net. Cada diapositiva i cada PDF modificats es renderitzen i s’inspeccionen per detectar solapaments, textos tallats i errors de maquetació abans de mostrar-los al professor. Un cop aprovats, els materials es pugen a Moodle amb les notificacions desactivades i sense publicacions automàtiques al fòrum.

```mermaid
flowchart LR
    A["Petició del professor<br/>contingut, format o paquet de sessió"] --> B["Lectura en directe de la presentació màster"]
    B --> C["Captures d'interfície en només lectura<br/>i documentació oficial"]
    C --> D["Actualització de la presentació màster<br/>exports per sessió i enunciats PDF"]
    D --> E["Control visual obligatori del render"]
    E --> F{"Validació del professor"}
    F -->|"Ajustos"| B
    F -->|"Aprovat"| G["Pujada silenciosa a Moodle<br/>sense notificacions ni fòrum"]
```

### Flux 2. Calibratge multimodal de l’avaluació, llibre de qualificacions de Moodle i tancament acadèmic

Abans de les presentacions, la capa d’avaluació adapta el full mestre de l’edició anterior: criteris, fórmules de mitjana, herència de nota per grup i enllaç amb la pestanya de nota final. Durant les exposicions a l’aula, el professor envia notes breus i desestructurades, les entregues en PDF de l’alumnat i les auditories tècniques de només lectura de Google Ads. La capa contrasta el que s’ha presentat amb el que hi ha realment configurat, assenyala punts forts, llacunes i contradiccions, i proposa una puntuació calibrada i una retroalimentació constructiva per a cada equip. El professor revisa, ajusta i aprova. Només aleshores s’escriuen fórmules verificades i notes al full de càlcul mestre, s’introdueixen notes, retroalimentació i assistència al llibre de qualificacions de Moodle i es comprova el resultat després de recarregar la pàgina, i es prepara un esborrany editable de correu de tancament per a coordinació acadèmica. El professor revisa i envia aquest esborrany.

```mermaid
flowchart TD
    A["Notes en directe del professor<br/>PDF de l'alumnat i auditories Ads en només lectura"] --> B["Contrast i detecció d'incoherències"]
    B --> C["Proposta de nota calibrada<br/>i retroalimentació constructiva"]
    C --> D{"Validació i ajustos del professor"}
    D -->|"Ajustos"| C
    D -->|"Aprovat"| E["Fórmules i notes verificades<br/>al full de càlcul mestre"]
    E --> F["Entrada al llibre de Moodle<br/>notes, retroalimentació i assistència"]
    F --> G["Verificació del llibre després de recarregar"]
    G --> H["Esborrany editable de correu de tancament<br/>per a coordinació acadèmica"]
    H --> I{"Revisió i enviament pel professor"}
```

### Flux 3. Producció audiovisual local-first i pipeline d’R+D

El professor aporta l’objectiu didàctic, l’estructura de blocs i, quan cal, una gravació breu de referència o captures netes d’un compte de pràctiques. La preproducció comprova la terminologia vigent de Google Ads, redacta un guió pensat per a locució i un storyboard escena per escena, i proposa opcions de títol. Després de l’aprovació, el motor comú sintetitza la veu en local amb `Qwen3-TTS` després del preprocessament fonètic, contrasta la presa amb el guió mitjançant `faster-whisper` i normalitza el volum a `-14 LUFS`. Els visuals surten de captures netejades i de làmines didàctiques programàtiques amb `Python/Pillow`. El lip-sync de l’avatar s’usa només a la introducció i al tancament. Els bancs locals `MuseTalk` i `SadTalker` donen suport a l’R+D. `FFmpeg` munta el vídeo a 25 fps exactes, amb subtítols SRT, un full de contacte i propostes de miniatura A/B. Quan el professor aprova la publicació i tria la miniatura, el vídeo es puja a YouTube en estat ocult, amb capítols i ubicació a la llista de reproducció. La capa de perfil de marca (`Base Comuna - Veu i Vídeo`) desa colors, tipografies, logotips, estil de miniatures i canal de destinació, de manera que el mateix motor pot servir un canal de curs o una marca personal.

```mermaid
flowchart TD
    A["Notes del professor i captures de referència"] --> B["Recerca 2026, guió i storyboard"]
    B --> C{"Validació del professor"}
    C -->|"Ajustos"| B
    C -->|"Aprovat"| D["Qwen3-TTS en local<br/>i preprocessament fonètic"]
    D --> E["Control faster-whisper<br/>i normalització a -14 LUFS"]
    E --> F["Captures netes<br/>i làmines Python/Pillow"]
    E --> G["Avatar selectiu a intro i tancament<br/>més R+D local MuseTalk i SadTalker"]
    F --> H["Muntatge FFmpeg a 25 fps exactes<br/>SRT, full de contacte i miniatures A/B"]
    G --> H
    H --> I{"Revisió final i OK de publicació"}
    I -->|"Aprovat"| J["Pujada oculta a YouTube<br/>capítols i llistes de reproducció"]
```

En màquines amb **16 GB de RAM**, la síntesi de veu local i la transcripció local no s’executen alhora.

---

## 4. Governança *human-in-the-loop*

El professor continua sent l’autoritat acadèmica. Els agents preparen feina reversible. Les accions irreversibles, comunicatives, avaluadores o facturables esperen una aprovació explícita.

| Preparació autònoma i reversible | Requereix aprovació explícita del professor |
|---|---|
| Llegir en directe diapositives, fulls, PDF, configuració de Moodle i estructura dels comptes de pràctiques | Escriure notes finals, compensacions o resultats d’assistència al full mestre o a Moodle |
| Fer captures de la interfície de Google Ads en només lectura i auditar configuracions contra els paràmetres del professor | Publicar materials a l’LMS, també en mode silenciós |
| Redactar esborranys de diapositives, notes del ponent, exports per sessió, enunciats PDF, guions i storyboards | Enviar qualsevol correu, missatge de l’LMS o notificació a l’alumnat |
| Renderitzar diapositives, PDF, fulls de contacte i miniatures, i informar d’errors visuals o de fórmula | Canviar rols d’accés de Google Ads, convidar o revocar usuaris, o concedir permisos per damunt del nivell estàndard d’alumne |
| Proposar notes calibrades i retroalimentació constructiva | Desar, publicar o activar campanyes, o generar qualsevol despesa publicitària |
| Executar síntesi de veu local, control `faster-whisper`, muntatge `FFmpeg` i bancs locals de lip-sync | Pujar, editar, publicar o esborrar un vídeo de YouTube; les pujades aprovades queden ocultes per defecte |
| Preparar esborranys editables de correu i paquets estructurats de traspàs | Aprovar crèdits d’animació d’avatar al núvol o qualsevol servei de pagament després d’una estimació de cost |
| Tornar a comprovar fórmules, l’estat del llibre de Moodle després de recarregar i els recursos desats a l’LMS després d’una escriptura autoritzada | Resoldre una escala inesperada de Moodle o una configuració dubtosa del llibre abans de cap canvi |

Límits de privadesa:

- La feina docent s’executa en un **compte docent dedicat i aïllat**, separat dels comptes personals o d’agència.
- Les credencials es desen en una **caixa forta**. No es pengen al xat, no es pugen al repositori i no es desen en carpetes compartides.
- Aquesta documentació pública exposa **zero dades d’alumnat**, qualificacions, identificadors de compte o documents interns de cap universitat.
- **Zero notes o correus no aprovats** surten del sistema.
- Els comptes de pràctiques operen amb **zero despesa publicitària**.
- Els permisos de Google Ads de l’alumnat es queden en **estàndard** com a màxim.
- Les pujades a YouTube són **ocultes per defecte**.
- Les gravacions originals de veu es queden **només en local**.

---

## 5. Eines, stack i arquitectura de privadesa

- **Grok Bot** — agents docents acotats, memòria persistent del curs, skills reutilitzables i operació sota demanda durant les sessions intensives.
- **Google Workspace** — Drive, Slides, Sheets, Docs i Gmail al compte docent dedicat. Els fitxers en directe són la font de veritat.
- **Google Ads MCC** — un compte gestor de prova i 9 subcomptes de pràctiques d’equip, usats per a pràctica real de campanyes, auditoria en només lectura i captura de la interfície en directe, amb zero despesa publicitària.
- **Moodle LMS** — publicació silenciosa de materials i entrada verificada al llibre de qualificacions mitjançant automatització autenticada del navegador, amb les credencials a la caixa forta.
- **Qwen3-TTS** — síntesi de veu local amb preprocessament fonètic, perquè les gravacions originals no surtin de la màquina.
- **faster-whisper** — control local de guió contra àudio, regenerant només els fragments amb errors de dicció.
- **FFmpeg** — normalització de volum a `-14 LUFS`, muntatge a 25 fps exactes i generació de subtítols SRT.
- **Python + Pillow** — làmines didàctiques, captures netejades, fulls de contacte i propostes de miniatura.
- **YouTube Data API** — pujada oculta, miniatures, pistes de subtítols, capítols i llistes del curs, només després de l’aprovació del professor.
- **R+D local de lip-sync** — animació selectiva de l’avatar a la introducció i al tancament, amb bancs `MuseTalk` i `SadTalker` en entorns locals separats.

L’arquitectura de privadesa segueix la mateixa separació que la resta de l’ecosistema. Les operacions del curs es queden al compte docent aïllat. L’evidència de pràctiques es recull en només lectura. La veu i la transcripció es queden en local. La documentació compartida de marca (`Base Comuna - Veu i Vídeo`) desa guions, perfils de marca en JSON i registres de canvis, i no desa mai credencials.

---

## 6. Estat actual i full de ruta

**En producció avui**

- Un MCC de prova de Google Ads amb 9 subcomptes de pràctiques d’equip, permisos d’alumnat com a màxim estàndard i zero despesa publicitària.
- Auditoria en només lectura de les configuracions dels comptes de pràctiques, més captures reals de la interfície per al temari i el vídeo.
- Manteniment de la presentació màster contra la interfície vigent de Google Ads, amb notes del ponent basades en documentació oficial, control visual obligatori, exports per sessió sense notes del ponent i enunciats en PDF net.
- Publicació silenciosa a Moodle dels materials i enunciats de cada sessió.
- Contrast de notes d’aula en directe, PDF de l’alumnat i auditories tècniques, amb propostes de nota calibrada i retroalimentació personalitzada.
- Després de l’aprovació del professor: fórmules verificades al full mestre, entrada al llibre de Moodle comprovada després de recarregar i esborranys editables de correu de tancament acadèmic.
- Producció de vídeo local-first d’extrem a extrem: `Qwen3-TTS`, control `faster-whisper`, `-14 LUFS`, 25 fps exactes, SRT, full de contacte, miniatures A/B i pujada oculta a YouTube amb capítols i llistes.
- Separació modular entre el motor comú de producció i la capa de perfil de marca `Base Comuna - Veu i Vídeo`.

**Següents passos per a les properes edicions del curs**

1. Configurar l’accés directe de només lectura del connector al MCC de pràctiques de l’edició corrent, perquè les comprovacions de campanya durant les exposicions no depenguin d’auditories exportades a mà.
2. Executar una revisió prèvia de l’estructura de Moodle (activitats, escales, ponderacions i llistat) perquè el full mestre i l’LMS quedin alineats des de la primera sessió.
3. Afegir rutines de control pre-sessió: permisos dels comptes de pràctiques, enllaços vius del temari i materials de sessió publicats.
4. Produir una preauditoria estructurada de cada subcompte de pràctiques contra la llista de verificació del professor (estructura de campanyes, tipus de concordança, paraules clau negatives, extensions) com a suport a la correcció humana.
5. Després de l’avís de tancament, vigilar el correu de coordinació acadèmica només per a fites concretes: confirmació de publicació de notes, obertura del període de revisió i actes disponibles per signar.

**Següents passos per a futurs cursos universitaris**

1. Mantenir un mapa viu que vinculi cada diapositiva i cada vídeo formatiu tant amb les sessions presencials intensives com amb els mòduls d’un curs en línia asincrònic, de manera que un canvi de Google Ads aixequi l’avís d’actualització en tots dos formats.
2. Reutilitzar els mateixos quatre pilars en altres tallers intensius: canviar la plataforma de pràctiques, conservar les regles *human-in-the-loop* i conservar el patró de publicació silenciosa a l’LMS i de tancament de l’avaluació.
3. Reduir el cost d’animació de l’avatar per vídeo amb un tancament preanimat reutilitzable per al canal, animant només la introducció, i avaluar APIs d’avatar de pagament per ús.
4. Ampliar el lip-sync local i híbrid per a peces curtes on una animació més lleugera sigui suficient.
5. Parametritzar plantilles multimarca perquè la paleta, la tipografia, l’estil d’introducció i tancament i les miniatures canviïn a partir d’un únic fitxer de configuració per canal o curs.
