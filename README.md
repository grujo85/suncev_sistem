🌌 Solaris V3 - Cinematic 3D Solar System

Solaris V3 je interaktivna simulacija Sunčevog sistema izgrađena pomoću Three.js biblioteke. Fokus projekta je na postizanju "cinematic" izgleda kroz napredno osvetljenje, teksture visoke rezolucije i efekte post-produkcije direktno u brauzeru.
✨ Ključne Karakteristike

    Realistično osvetljenje: Centralni PointLight izvor unutar Sunca koji baca dinamičke senke na planete i prstenove.

    Bloom Efekat: Korišćenje UnrealBloomPass za postizanje sjaja (glow) Sunca i atmosferske dubine.

    Interaktivna Kamera: Potpuna sloboda kretanja pomoću OrbitControls (zumiranje, rotacija, panovanje).

    Optimizovan rendering: Implementiran EffectComposer za glatke prelaze i visokokvalitetni antialiasing.

    Proceduralne zvezde: Sistem od 15,000 nasumično generisanih zvezda sa varijacijama u boji za realističan svemirski ambijent.

🛠️ Tehnologije

    Three.js (v0.160.0)

    HTML5 / CSS3

    JavaScript (ES6+ moduli)

    Post-processing stack: RenderPass, UnrealBloomPass, OutputPass.

🎮 Kontrole
Komanda	Akcija
Levi klik + Miš	Rotacija kamere oko centra sistema
Skrol (Točkić)	Zumiranje (približavanje/udaljavanje)
Shift + Miš	Panovanje (pomeranje fokusa kamere)
🚀 Kako pokrenuti projekat

Pošto projekat koristi JavaScript module (importmaps), potrebno je pokrenuti ga preko lokalnog servera (zbog CORS polisa prilikom učitavanja tekstura).

    Kloniraj repozitorijum.

    Otvori folder u terminalu.

    Pokreni lokalni server (npr. koristeći VS Code Live Server ekstenziju ili komandu npx serve .).

    Otvori index.html u brauzeru.

🪐 Planete u sistemu

Sistem uključuje svih 8 planeta sa prilagođenim brzinama orbite i rotacije:

    Merkur, Venera, Zemlja, Mars (Unutrašnje planete)

    Jupiter, Saturn (sa prstenovima), Uran, Neptun (Gasni i ledeni giganti)
