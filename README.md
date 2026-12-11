# Šolski planer (Android Studio, Java)

Aplikacija za beleženje šolskih nalog. Združuje vse komponente iz lekcij.

## Komponente iz lekcij

| Lekcija | Kje v aplikaciji |
|---|---|
| Gumb in dodajanje poslušalca | `MainActivity` – gumb »Dodaj nalogo« (`OnClickListener`), `AddTaskActivity` – gumba »Shrani« in »Prekliči«, poslušalec na Spinnerju in CheckBoxu |
| Odpiranje novega Activitija | `MainActivity` → `AddTaskActivity` z `Intent`, rezultat se vrne z `ActivityResultLauncher` |
| Layouts | `LinearLayout`, `FrameLayout`, `ConstraintLayout`, `ScrollView` (`res/layout/`) |
| Spinner – spustni seznam | Izbira predmeta v `AddTaskActivity` (seznam v `strings.xml`) |
| CheckBox in RadioButton | CheckBoxa »Pomembno« in »Opomnik«, RadioGroup z vrsto naloge |
| RecyclerView in Adapter | Seznam nalog na glavnem zaslonu (`TaskAdapter`, `item_task.xml`) |
| Toast in Stringi | Sporočila ob dodajanju, končanju in napaki; vsa besedila v `res/values/strings.xml` |
| Notifications | `NotificationHelper` – obvestilo, če je pri nalogi obkljukan »Opomnik« (kanal + dovoljenje za Android 13+) |

## Zagon

1. V Android Studiu: **File → Open** in izberi mapo `SolskiPlaner`.
2. Počakaj na Gradle Sync (potreben je internet).
3. Zaženi (▶) na emulatorju ali telefonu (minSdk 24).

Če Gradle Sync ne uspe, naredi nov projekt (**Empty Views Activity**, jezik **Java**, paket `com.example.solskiplaner`) in vanj prekopiraj vsebino mape `app/src/main` (Java datoteke, `res/`, `AndroidManifest.xml`) ter vrstice iz `dependencies` v `app/build.gradle`.

## Uporaba

1. Tapni **Dodaj nalogo**.
2. Vpiši naslov, izberi predmet in vrsto naloge, po želji označi »Pomembno« in »Opomnik«.
3. **Shrani**: naloga se pojavi na seznamu, prikaže se Toast, pri opomniku tudi obvestilo.
4. **Končano** nalogo odstrani s seznama.
