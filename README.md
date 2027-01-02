# भागवतस्तोत्रसुधा

All the stutis of the Śrīmad Bhāgavatam, one folder for each skandha. The list starts from the 75 stutis of the Gita Press भागवतस्तुतिसंग्रह; 23 more were added from the Bhāgavatam itself. Another 56 came from a second pass over the whole text (December 2026): the short prayers, the opening and closing maṅgalas, the dhyānas and the gītās. `bhagavata-stotra-sudha.tex` is the book, in the order of the text.

The verses come from [Bhagavatam-GitaPress](https://github.com/stotrasamhita/Bhagavatam-GitaPress), in house spelling. **Correct a verse there, not here:** once a day `sync_verses.py` of [stotra-utils](https://github.com/stotrasamhita/stotra-utils) copies the verses that have changed and pushes them to this repository. `source-exceptions.tsv` lists the verses that differ on purpose, and those held back because the full text has to be looked at. It was compared by script with the GRETIL text: slips of the extraction were corrected against the printed page, and true variants were left as Gita Press has them. The `%` after a verse is its place in the Bhāgavatam.

**Not proofread yet.** Doubtful readings are marked `% ?` in the files, and counted in the last column below; none is open now (2027-01-02).

## Building

```bash
latexmk -xelatex bhagavata-stotra-sudha.tex
```

It needs XeLaTeX and the fonts Sanskrit 2003 and Candara. `shloka.sty`, `autocols.sty`, `devata.sty`, `preamble.tex` and `devata-images/` are copies from [stotra-sangrahah](https://github.com/stotrasamhita/stotra-sangrahah), so that this folder builds by itself.

## Stotras shared with स्तोत्रमहोदधिः

This repository has the complete collection. [स्तोत्रमहोदधिः](https://github.com/stotrasamhita/stotra-sangrahah) has only a selection from it, as copies. `shared.tsv` lists the stotras kept in both places, and with the two repositories side by side,

```bash
python3 check_shared.py
```

shows any whose text differs. Their verses are synced from the full text in both; **correct anything else in both.** When another one is taken into स्तोत्रमहोदधिः, add its line to `shared.tsv`.

## The stotras

| Bhāgavatam | Stuti | File | `% ?` |
|---|---|---|---|
| 1.1.1–3, 1.2.2–4 | श्रीमद्भागवत-मङ्गलाचरणम् | `skandha-01/BhagavataMangalacharanam.tex` |  |
| 1.7.22–25 | अर्जुनकृत-श्रीकृष्णस्तुतिः | `skandha-01/ArjunakrtaKrishnaStuti.tex` |  |
| 1.8.9–10 | उत्तराकृत-श्रीकृष्णप्रार्थना | `skandha-01/UttaraPrarthana.tex` |  |
| 1.8.18–43 | कुन्तीस्तुतिः | `skandha-01/KuntiStuti.tex` |  |
| 1.9.32–42 | भीष्मस्तुतिः | `skandha-01/BhishmaStuti.tex` |  |
| 1.10.21–30 | इन्द्रप्रस्थपुरस्त्रीकृत-श्रीकृष्णस्तुतिः | `skandha-01/PuraStriStuti.tex` |  |
| 1.11.6–9 | द्वारकावासिकृत-श्रीकृष्णस्तुतिः | `skandha-01/DvarakavasiStuti.tex` |  |
| 2.4.12–24 | शुककृत-मङ्गलाचरणम् | `skandha-02/ShukakrtaMangalam.tex` |  |
| 2.9.30–36 | चतुःश्लोकी भागवतम् | `skandha-02/ChatuhshlokiBhagavatam.tex` |  |
| 3.4.15–18 | उद्धवकृत-श्रीकृष्णप्रार्थना | `skandha-03/UddhavaPrarthana.tex` |  |
| 3.5.38–50 | तत्त्वदेवकृत-भगवत्स्तुतिः | `skandha-03/TattvaDevaStuti.tex` |  |
| 3.9.1–25 | ब्रह्मकृत-भगवत्स्तुतिः | `skandha-03/BrahmaStuti.tex` |  |
| 3.13.34–45 | ऋषिकृत-यज्ञवराहस्तुतिः | `skandha-03/YajnaVarahaStuti.tex` |  |
| 3.15.4–9 | देवकृत-ब्रह्मस्तुतिः | `skandha-03/DevakrtaBrahmaStuti.tex` |  |
| 3.15.46–50 | सनकादिकुमारकृत-भगवत्स्तुतिः | `skandha-03/KumaraStuti.tex` |  |
| 3.16.16–25 | सनकादिकुमारकृत-वैकुण्ठनाथस्तुतिः | `skandha-03/KumarakrtaVaikunthaStuti.tex` |  |
| 3.21.13–21 | कर्दमकृत-भगवत्स्तुतिः | `skandha-03/KardamaStuti.tex` |  |
| 3.24.27–34 | कर्दमकृत-कपिलस्तुतिः | `skandha-03/KardamakrtaKapilaStuti.tex` |  |
| 3.25.7–11 | देवहूतिकृत-कपिलप्रार्थना | `skandha-03/DevahutiPrarthana.tex` |  |
| 3.31.12–21 | गर्भस्थजीवकृत-भगवत्स्तुतिः | `skandha-03/GarbhasthaJivaStuti.tex` |  |
| 3.33.2–8 | देवहूतिकृत-कपिलस्तुतिः | `skandha-03/DevahutiStuti.tex` |  |
| 4.1.56–57 | देवकृत-नरनारायणस्तुतिः | `skandha-04/DevakrtaNaranarayanaStuti.tex` |  |
| 4.4.11–16 | सतीकृत-शिवमहिमस्तुतिः | `skandha-04/SatikrtaShivaMahima.tex` |  |
| 4.6.42–53 | ब्रह्मकृत-रुद्रस्तुतिः | `skandha-04/BrahmakrtaRudraStuti.tex` |  |
| 4.7.13–15 | दक्षकृत-शिवस्तुतिः | `skandha-04/DakshakrtaShivaStuti.tex` |  |
| 4.7.26–47 | दक्षयज्ञे भगवत्स्तुतिः | `skandha-04/DakshayajnaStuti.tex` |  |
| 4.9.6–17 | ध्रुवस्तुतिः | `skandha-04/DhruvakrtaBhagavatStavam.tex` |  |
| 4.17.29–36 | पृथिवीकृत-पृथुस्तुतिः | `skandha-04/PrithiviStuti.tex` |  |
| 4.20.23–31 | पृथुकृत-भगवत्स्तुतिः | `skandha-04/PrithuStuti.tex` |  |
| 4.24.33–79 | रुद्रगीतम् | `skandha-04/RudraGitam.tex` |  |
| 4.30.22–42 | प्रचेतःकृत-भगवत्स्तुतिः | `skandha-04/PrachetasStuti.tex` |  |
| 5.3.4–15 | ऋत्विक्कृत-भगवत्स्तुतिः | `skandha-05/RtvikStuti.tex` |  |
| 5.12.1–2, 5.13.21–23 | रहूगणकृत-जडभरतस्तुतिः | `skandha-05/RahuganaStuti.tex` |  |
| 5.17.17–24 | भवकृत-सङ्कर्षणस्तुतिः | `skandha-05/SankarshanaStuti.tex` |  |
| 5.18.2–6 | भद्रश्रवःकृत-हयशीर्षस्तुतिः | `skandha-05/HayashirshaStuti.tex` |  |
| 5.18.8–14 | प्रह्लादकृत-नृसिंहस्तुतिः (हरिवर्षे) | `skandha-05/PrahladakrtaNrisimhaStuti-Harivarsha.tex` |  |
| 5.18.18–23 | लक्ष्मीकृत-कामदेवस्तुतिः | `skandha-05/LakshmikrtaKamadevaStuti.tex` |  |
| 5.18.25–28 | मनुकृत-मत्स्यस्तुतिः | `skandha-05/ManukrtaMatsyaStuti.tex` |  |
| 5.18.30–33 | अर्यमकृत-कूर्मस्तुतिः | `skandha-05/AryamakrtaKurmaStuti.tex` |  |
| 5.18.35–39 | भूमिकृत-वराहस्तुतिः | `skandha-05/BhumikrtaVarahaStuti.tex` |  |
| 5.19.3–8 | हनूमत्कृत-श्रीरामस्तुतिः | `skandha-05/HanumatkrtaRamaStuti.tex` |  |
| 5.19.11–15 | नारदकृत-नरनारायणस्तुतिः | `skandha-05/NaradakrtaNaranarayanaStuti.tex` |  |
| 5.19.21–28 | देवकृत-भारतवर्षस्तुतिः | `skandha-05/DevakrtaBharataStuti.tex` |  |
| 5.20.5, 5.20.12, 5.20.17, 5.20.23, 5.20.28, 5.20.33 | षड्द्वीपवासिमन्त्राः | `skandha-05/DvipaMantrah.tex` |  |
| 5.23.4–9 | शिशुमारसंस्थान-भगवदुपस्थानम् | `skandha-05/ShishumaraStuti.tex` |  |
| 5.25.9–13 | नारदकृत-अनन्तस्तुतिः | `skandha-05/NaradakrtaAnantaStuti.tex` |  |
| 6.4.23–34 | हंसगुह्यस्तोत्रम् | `skandha-06/HamsaguhyaStotram.tex` |  |
| 6.8.12–34 | नारायणकवचम् | `skandha-06/NarayanaKavacham.tex` |  |
| 6.9.21–45 | देवकृत-नारायणस्तुतिः | `skandha-06/DevakrtaNarayanaStuti.tex` |  |
| 6.11.24–27 | वृत्रकृत-भगवत्स्तुतिः | `skandha-06/VrtraStuti.tex` |  |
| 6.16.18–25 | नारदोपदिष्टा सङ्कर्षणविद्या | `skandha-06/SankarshanaVidya.tex` |  |
| 6.16.34–48 | चित्रकेतुकृत-सङ्कर्षणस्तुतिः | `skandha-06/ChitraketuStuti.tex` |  |
| 6.19.4–8, 6.19.11–14 | पुंसवनव्रते लक्ष्मीनारायणस्तोत्रम् | `skandha-06/LakshmiNarayanaStotram-PumsavanaVratam.tex` |  |
| 7.3.26–38 | हिरण्यकशिपुकृत-ब्रह्मस्तुतिः | `skandha-07/HiranyakashipukrtaBrahmaStuti.tex` |  |
| 7.5.23–24 | नवलक्षणा भक्तिः | `skandha-07/NavalakshanaBhakti.tex` |  |
| 7.8.40–56 | देवादिकृत-नृसिंहस्तुतिः | `skandha-07/DevakrtaNrisimhaStuti.tex` |  |
| 7.9.8–50 | प्रह्लादकृत-नृसिंहस्तुतिः | `skandha-07/PrahladaStuti.tex` |  |
| 7.10.2–10 | प्रह्लादप्रार्थना | `skandha-07/PrahladaPrarthana.tex` |  |
| 7.10.26–29 | ब्रह्मकृत-नृसिंहस्तुतिः | `skandha-07/BrahmakrtaNrisimhaStuti.tex` |  |
| 8.1.9–16 | स्वायम्भुवमनुकृत-भगवत्स्तुतिः | `skandha-08/SvayambhuvaManuStuti.tex` |  |
| 8.3.2–29 | गजेन्द्रमोक्षः | `skandha-08/GajendraMoksha.tex` |  |
| 8.4.17–25 | गजेन्द्रमोक्षे प्रातःस्मरणम् | `skandha-08/GajendraMokshaPratahSmaranam.tex` |  |
| 8.5.26–50 | ब्रह्मकृत-अजितस्तुतिः | `skandha-08/BrahmakrtaAjitaStuti.tex` |  |
| 8.6.8–15 | ब्रह्मकृत-भगवत्स्तुतिः (समुद्रमथने) | `skandha-08/BrahmakrtaBhagavatStuti.tex` |  |
| 8.7.21–35 | प्रजापतिकृत-शिवस्तुतिः | `skandha-08/PrajapatikrtaShivaStuti.tex` |  |
| 8.12.4–13 | शिवकृत-भगवत्स्तुतिः | `skandha-08/ShivakrtaBhagavatStuti.tex` |  |
| 8.16.29–37 | पयोव्रतस्तोत्रम् | `skandha-08/PayovrataStotram.tex` |  |
| 8.17.8–10 | अदितिकृत-भगवत्स्तुतिः | `skandha-08/AditiStuti.tex` |  |
| 8.17.25–28 | ब्रह्मकृत-वामनस्तुतिः | `skandha-08/BrahmakrtaVamanaStuti.tex` |  |
| 8.18.29–31 | बलिकृतं वामनस्वागतम् | `skandha-08/BalikrtaVamanaSvagatam.tex` |  |
| 8.22.2–11 | बलिकृत-वामनस्तुतिः | `skandha-08/BaliStuti.tex` |  |
| 8.22.20–20 | विन्ध्यावलिकृत-वामनस्तुतिः | `skandha-08/VindhyavaliStuti.tex` |  |
| 8.22.21–23 | ब्रह्मकृत-वामनप्रार्थना | `skandha-08/BrahmaPrarthana-BaliMoksha.tex` |  |
| 8.23.6–8 | प्रह्लादकृत-वामनस्तुतिः | `skandha-08/PrahladakrtaVamanaStuti.tex` |  |
| 8.24.25–30 | सत्यव्रतकृत-मत्स्यस्तुतिः | `skandha-08/SatyavratakrtaMatsyaStuti.tex` |  |
| 8.24.46–53 | सत्यव्रतकृत-मत्स्यस्तुतिः | `skandha-08/SatyavrataStuti.tex` |  |
| 9.5.3–11 | अम्बरीषकृत-सुदर्शनस्तुतिः | `skandha-09/SudarshanaStuti.tex` |  |
| 9.8.22–27 | अंशुमत्कृत-कपिलस्तुतिः | `skandha-09/AmshumatkrtaKapilaStuti.tex` |  |
| 9.11.6–7 | ब्राह्मणकृत-श्रीरामस्तुतिः | `skandha-09/BrahmanakrtaRamaStuti.tex` |  |
| 10.2.11–12 | दुर्गानामानि | `skandha-10/DurgaNamani.tex` |  |
| 10.2.26–41 | देवकृत-गर्भस्तुतिः | `skandha-10/GarbhaStuti.tex` |  |
| 10.3.13–22 | वसुदेवकृत-श्रीकृष्णस्तुतिः | `skandha-10/VasudevaStuti.tex` |  |
| 10.3.24–31 | देवकीकृत-श्रीकृष्णस्तुतिः | `skandha-10/DevakiStuti.tex` |  |
| 10.6.22–29 | बालरक्षा | `skandha-10/Balaraksha.tex` |  |
| 10.10.29–38 | नलकूबरमणिग्रीवकृत-श्रीकृष्णस्तुतिः | `skandha-10/NalakubaraManigrivaStuti.tex` |  |
| 10.14.1–40 | ब्रह्मकृत-श्रीकृष्णस्तुतिः | `skandha-10/BrahmakrtaKrishnaStuti.tex` |  |
| 10.16.33–53 | नागपत्नीकृत-श्रीकृष्णस्तुतिः | `skandha-10/NagapatniStuti.tex` |  |
| 10.16.56–59 | कालियकृत-श्रीकृष्णस्तुतिः | `skandha-10/KaliyaStuti.tex` |  |
| 10.21.5 | वेणुगोपालध्यानम् | `skandha-10/BarhapidamDhyanam.tex` |  |
| 10.21.7–19 | वेणुगीतम् | `skandha-10/VenuGitam.tex` |  |
| 10.22.4 | गोपीकृत-कात्यायनीमन्त्रः | `skandha-10/KatyayaniMantra.tex` |  |
| 10.23.38–51 | यज्वब्राह्मणानुतापः | `skandha-10/YajvaBrahmanaStuti.tex` |  |
| 10.27.4–13 | इन्द्रकृत-श्रीकृष्णस्तुतिः | `skandha-10/IndraStuti.tex` |  |
| 10.27.19–21 | सुरभिकृत-श्रीकृष्णस्तुतिः | `skandha-10/SurabhiStuti.tex` |  |
| 10.28.5–8 | वरुणकृत-श्रीकृष्णस्तुतिः | `skandha-10/VarunaStuti.tex` |  |
| 10.29.31–41 | प्रणयगीतम् | `skandha-10/PranayaGitam.tex` |  |
| 10.31.1–19 | गोपीगीतम् | `skandha-10/GopiGitam.tex` |  |
| 10.34.15–17 | सुदर्शनकृत-श्रीकृष्णस्तुतिः | `skandha-10/SudarshanakrtaKrishnaStuti.tex` |  |
| 10.35.2–25 | युगलगीतम् | `skandha-10/YugalaGitam.tex` |  |
| 10.37.11–24 | नारदकृत-श्रीकृष्णस्तुतिः | `skandha-10/NaradakrtaKrishnaStuti.tex` |  |
| 10.39.19–30 | गोपीविलापः | `skandha-10/GopiVilapah.tex` |  |
| 10.40.1–30 | अक्रूरस्तुतिः | `skandha-10/AkruraStuti.tex` |  |
| 10.41.11–16 | अक्रूरकृत-श्रीकृष्णप्रार्थना | `skandha-10/AkruraPrarthana.tex` |  |
| 10.41.45–48 | सुदामकृत-रामकृष्णस्तुतिः | `skandha-10/SudamakrtaRamaKrishnaStuti.tex` |  |
| 10.44.13–16 | मथुरापुरस्त्रीगीतम् | `skandha-10/MathuraStriGitam.tex` |  |
| 10.47.12–21 | भ्रमरगीतम् | `skandha-10/BhramaraGitam.tex` |  |
| 10.47.58–63 | उद्धवकृत-गोपीस्तुतिः | `skandha-10/UddhavakrtaGopiStuti.tex` |  |
| 10.48.17–27 | अक्रूरकृत-रामकृष्णस्तुतिः | `skandha-10/AkrurakrtaRamaKrishnaStuti.tex` |  |
| 10.49.11–13 | कुन्तीकृत-श्रीकृष्णप्रार्थना | `skandha-10/KuntiPrarthana.tex` |  |
| 10.51.46–58 | मुचुकुन्दस्तुतिः | `skandha-10/MuchukundaStuti.tex` |  |
| 10.52.37–43 | रुक्मिणीसन्देशः | `skandha-10/RukminiSandesha.tex` |  |
| 10.53.46 | रुक्मिणीकृत-अम्बिकाप्रार्थना | `skandha-10/RukminikrtaAmbikaPrarthana.tex` |  |
| 10.56.26–28 | जाम्बवत्कृत-श्रीकृष्णस्तुतिः | `skandha-10/JambavatkrtaKrishnaStuti.tex` |  |
| 10.59.25–31 | भूमिकृत-श्रीकृष्णस्तुतिः | `skandha-10/BhumikrtaKrishnaStuti.tex` |  |
| 10.60.34–46 | रुक्मिणीकृत-श्रीकृष्णस्तुतिः | `skandha-10/RukminiStuti.tex` |  |
| 10.63.25–28 | माहेश्वरज्वरकृत-श्रीकृष्णस्तुतिः | `skandha-10/JvaraStuti.tex` |  |
| 10.63.34–45 | रुद्रकृत-श्रीकृष्णस्तुतिः | `skandha-10/RudrakrtaKrishnaStuti.tex` |  |
| 10.64.26–29 | नृगकृत-श्रीकृष्णस्तुतिः | `skandha-10/NrigaStuti.tex` |  |
| 10.65.26–27 | यमुनाकृत-बलरामस्तुतिः | `skandha-10/YamunakrtaBalaramaStuti.tex` |  |
| 10.68.44–48 | कौरवकृत-बलरामस्तुतिः | `skandha-10/KauravakrtaBalaramaStuti.tex` |  |
| 10.70.25–30 | बद्धराजसन्देशः | `skandha-10/BaddharajaSandesha.tex` |  |
| 10.70.37–39 | नारदकृत-श्रीकृष्णस्तुतिः (सुधर्मायाम्) | `skandha-10/NaradakrtaKrishnaStuti-Sudharma.tex` |  |
| 10.73.8–16 | मुक्तराजकृत-श्रीकृष्णस्तुतिः | `skandha-10/MuktarajaStuti.tex` |  |
| 10.84.16–26 | मुनिकृत-श्रीकृष्णस्तुतिः | `skandha-10/MunikrtaKrishnaStuti.tex` |  |
| 10.85.3–20 | वसुदेवकृत-रामकृष्णस्तुतिः | `skandha-10/VasudevakrtaRamaKrishnaStuti.tex` |  |
| 10.85.29–33 | देवकीकृत-रामकृष्णस्तुतिः | `skandha-10/DevakikrtaRamaKrishnaStuti.tex` |  |
| 10.85.39–46 | बलिकृत-रामकृष्णस्तुतिः | `skandha-10/BalikrtaRamaKrishnaStuti.tex` |  |
| 10.86.31–36 | बहुलाश्वकृत-श्रीकृष्णस्तुतिः | `skandha-10/BahulashvakrtaKrishnaStuti.tex` |  |
| 10.86.44–49 | श्रुतदेवकृत-श्रीकृष्णस्तुतिः | `skandha-10/ShrutadevaStuti.tex` |  |
| 10.87.14–41 | वेदस्तुतिः | `skandha-10/VedaStuti.tex` |  |
| 10.90.15–24 | महिषीगीतम् | `skandha-10/MahishiGitam.tex` |  |
| 10.90.48 | जयति जननिवासः | `skandha-10/JayatiJananivasah.tex` |  |
| 11.5.29–30 | द्वापरयुगे भगवन्नमस्कारः | `skandha-11/DvaparaNamaskara.tex` |  |
| 11.5.33–34 | करभाजनोक्ता महापुरुषवन्दना | `skandha-11/DhyeyamSada.tex` |  |
| 11.6.7–19 | देवकृत-श्रीकृष्णस्तुतिः | `skandha-11/DevakrtaKrishnaStuti.tex` |  |
| 11.6.42–49 | उद्धवकृत-श्रीकृष्णस्तुतिः | `skandha-11/UddhavakrtaKrishnaStuti.tex` |  |
| 11.7.14–18 | उद्धवकृत-शरणागतिः | `skandha-11/UddhavaSharanagati.tex` |  |
| 11.29.37–40 | उद्धवकृत-श्रीकृष्णस्तुतिः (बदरीप्रस्थाने) | `skandha-11/UddhavakrtaKrishnaStuti-Badari.tex` |  |
| 12.6.2–7 | परीक्षित्कृत-शुकस्तुतिः | `skandha-12/ParikshitkrtaShukaStuti.tex` |  |
| 12.6.67–72 | याज्ञवल्क्यकृत-सूर्यस्तुतिः | `skandha-12/YajnavalkyakrtaSuryaStuti.tex` |  |
| 12.8.40–49 | मार्कण्डेयकृत-नरनारायणस्तुतिः | `skandha-12/MarkandeyaStuti.tex` |  |
| 12.9.4–6 | मार्कण्डेयकृत-नरनारायणप्रार्थना | `skandha-12/MarkandeyaPrarthana.tex` |  |
| 12.10.28–34 | मार्कण्डेयकृत-शिवस्तुतिः | `skandha-12/MarkandeyakrtaShivaStuti.tex` |  |
| 12.12.66–68, 12.13.1, 12.13.19–23 | श्रीमद्भागवतोपसंहार-मङ्गलम् | `skandha-12/BhagavataUpasamharaMangalam.tex` |  |

Appendices, after the twelfth skandha: ध्यानानि (six) and गीताः (four).

| Bhāgavatam | Stuti | File | `% ?` |
|---|---|---|---|
| 2.1.23–38 | विराट्पुरुषध्यानम् | `skandha-02/ViratpurushaDhyanam.tex` |  |
| 2.2.8–13 | हृदयस्थपुरुषध्यानम् | `skandha-02/HridayasthaPurushaDhyanam.tex` |  |
| 3.28.13–33 | कपिलोक्तं भगवद्ध्यानम् | `skandha-03/KapiloktaBhagavadDhyanam.tex` |  |
| 4.6.33–39 | वटमूलस्थ-शिवध्यानम् | `skandha-04/VatamulasthaShivaDhyanam.tex` |  |
| 4.8.45–51 | नारदोक्तं भगवद्ध्यानम् | `skandha-04/NaradoktaBhagavadDhyanam.tex` |  |
| 11.14.36–46 | उद्धवायोपदिष्टं भगवद्ध्यानम् | `skandha-11/UddhavayaBhagavadDhyanam.tex` |  |
| 11.8.30–42 | पिङ्गलागीतम् | `skandha-11/PingalaGitam.tex` |  |
| 11.16.1–41 | श्रीकृष्णोक्त-विभूतियोगः | `skandha-11/VibhutiYogah.tex` |  |
| 11.23.42–58 | भिक्षुगीतम् | `skandha-11/BhikshuGitam.tex` |  |
| 11.26.7–24 | ऐलगीतम् | `skandha-11/AilaGitam.tex` |  |
