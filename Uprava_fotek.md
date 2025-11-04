# 🎨 GIMP – Úprava fotografií pro začátečníky

---

## 🧩 1. Barvy / Exposure (Expozice)

**Popis:**  
Slouží ke zesvětlení stínů a středních tónů bez přepálení světlých částí.

**Parametry:**
- **Black level (Černý bod):** Určuje hranici, od které jsou nejtmavší části obrázku považovány za černé.  
- **Exposure (Expozice):** Mění jas středních tónů – kladná hodnota zesvětluje, záporná ztmavuje.

**Doporučení:**  
- Sleduj histogram – špičky vpravo znamenají přepálení (ztrátu detailů ve světlech).

---

## 🌗 2 Shadows and Highlights (Stíny a světla)

**Popis:**  
Zjasňuje stíny a ztmavuje světlé části, čímž zvyšuje dynamický rozsah fotografie.

**Parametry:**
- **Shadows (Stíny)** – zesvětlení tmavých oblastí  
- **Highlights (Světla)** – ztmavení světlých oblastí  
- **White point adjustment** – nastavuje kontrast bílých oblastí  
- **Radius (Poloměr)** – určuje rozsah úprav kolem hran (velké hodnoty mohou způsobit „halo efekt“)  
- **Compress** – vyvažuje sílu úpravy (vyšší = přirozenější výsledek)

---

## ⚙️ 3. Levels (Úrovně)

**Popis:**  
Slouží k úpravě kontrastu a jasu obrazu. Lze použít pro **Value**, **Red**, **Green** nebo **Blue** kanál.

**Ovládání:**
- Levý posuvník – **stíny (shadows)**  
- Prostřední – **střední tóny (midtones)**  
- Pravý – **světla (highlights)**

**Barvy a směry:**
- Pokud posouváme **doprava** → přidáváme **doplňkovou barvu**.  
- Pokud posouváme **doleva** → posilujeme **barvu daného kanálu**, který upravujeme.

**Doporučení:**
- Sleduj, aby se histogram **neořezal** (ztráta detailů).

---

## 🌡️ 4. Color Temperature (Barevná teplota)

**Popis:**  
Určuje, zda je snímek teplejší (žlutý/oranžový) nebo chladnější (modrý).

**Doporučení:**
- Pokud bílá působí šedě, posuň teplotu mírně k teplejším tónům.

---

## 🎨 5. Saturation (Sytost)

**Popis:**  
Zvyšuje nebo snižuje intenzitu barev.

**Doporučení:**
- Vyvaruj se přehnané saturace – barvy pak působí nepřirozeně.  
- Pokud máš barevný šum, sniž saturaci ve stínech.

---

## 🧰 6. Filtry / Vylepšit → Sharpen (Ostření)

**Popis:**  
Zvýrazňuje detaily a hrany, nejlépe pomocí **Unsharp Mask**.


---

## 🔇 7. Filtry / Vylepšit → Noise Reduction (Odstranění šumu)

**Popis:**  
Vyhlazuje obraz a potlačuje zrnitost.  
V GIMPu je hlavní parametr **Strength (Síla)**.

**Doporučení:**
- Příliš vysoká hodnota rozmaže detaily – hledej kompromis mezi čistotou a ostrostí.

---

## 💡 8. Filtry / Světlo a stín → Vignette (Vinětace)

**Popis:**  
Ztmaví nebo zesvětlí okraje snímku, čímž zvýrazní hlavní motiv uprostřed.

**Doporučení:**
- Radius: 0.8 – 1.2  
- Softness: 0.5 – 0.8  
- Darkness: –0.2 až –0.5  
- Vinětaci používej střídmě – silný efekt působí amatérsky.

---

## 📊 Jak číst histogram

- **Levá část:** Stíny  
- **Střed:** Střední tóny  
- **Pravá část:** Světla  
- Histogram bez krajních hodnot → málo kontrastu  
- Špičky na krajích → přepaly nebo ztráta detailů  

---

## ⚠️ Čemu se vyvarovat

- Úprav bez sledování histogramu → ztráta detailů  
- Přehnaná saturace nebo teplota → nepřirozené barvy  
- Dvojí ostření → vznik šumu  
- Silná vinětace → neprofesionální vzhled  
