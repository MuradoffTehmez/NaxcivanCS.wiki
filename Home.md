# NaxcivanCS Wiki

**0.2.2 · Oyun, proqram təminatı və server idarəetməsi**

Bu Wiki NaxcivanCS-in necə oynandığını, necə qurulduğunu və hazırda hansı sərhədlərə malik olduğunu izah edir. Hədəf məhsul Naxçıvan mövzulu 5v5 taktiki FPS-dir; 0.2.2 build-i multiplayer gunplay prototipidir.

## Haradan başlamalı?

| Oxucu | Oxu ardıcıllığı |
|---|---|
| İlk dəfə oynayan | [Oyun haqqında](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Game-Overview) → [Quraşdırma](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Installation) → [Oyunçu bələdçisi](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Player-Guide) |
| Gunplay/balansla maraqlanan | [Hərəkət](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Movement) → [Silahlar](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Weapons) → [Damage](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Damage-and-Armor) |
| Proqramçı | [Development](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Development) → [Arxitektura](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Architecture) → [Client](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Client) / [Server](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Dedicated-Server) |
| Network proqramçısı | [Protokol](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Network-Protocol) → [Prediction və lag compensation](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Netcode) |
| Server operatoru | [Dedicated server](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Dedicated-Server) → [Konfiqurasiya](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Configuration) → [Əməliyyatlar](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Operations) |
| Contributor | [Testlər](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Testing) → [Töhfə](https://github.com/MuradoffTehmez/NaxcivanCS/blob/0.2.2/CONTRIBUTING.md) → [Release](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Release-Workflow) |

## Məzmun xəritəsi

### Oyun

- [Vizyon və hazır funksiyalar](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Game-Overview)
- [İdarəetmə və ilk duel](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Player-Guide)
- [Hərəkət, kamera və nişan](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Movement)
- [Silah kataloqu, ammo, recoil](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Weapons)
- [Damage, armor və hit qeydiyyatı](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Damage-and-Armor)
- [Raund, bomba və economy hədəfləri](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Game-Modes-and-Economy)
- [Blockout xəritə və gələcək xəritələr](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Maps)

### Proqram təminatı

- [Quraşdırma](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Installation), [development workflow](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Development)
- [Arxitektura](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Architecture), [client](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Client), [dedicated server](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Dedicated-Server)
- [Wire protokolu](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Network-Protocol), [netcode](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Netcode)
- [Backend API nümunələri](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Backend-API), [konfiqurasiya](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Configuration)
- [UI, audio və localization](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/UI-Audio-and-Localization)
- [Testlər](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Testing), [server əməliyyatları](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Operations)
- [Təhlükəsizlik sərhədləri](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Security-and-Trust), [release/Wiki workflow](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Release-Workflow)
- [Problemlərin həlli](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Troubleshooting), [FAQ və terminlər](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/FAQ-and-Glossary)
- [Yol xəritəsi və layihə analizi](https://github.com/MuradoffTehmez/NaxcivanCS/wiki/Roadmap-and-Analysis)

## Statusları necə oxumalı?

**Tətbiq edilib** kodun işlək runtime axınına qoşulduğunu bildirir. **Qayda/skelet** model və ya test olunan helper olduğunu, lakin tam oyuna bağlanmadığını bildirir. **Plan** PRD hədəfidir. Avtomatik test, kod baxışı və manual test eyni sübut səviyyəsi deyil.

Build/game/content: 0.2.2. Git teqi: 0.2.2. Protocol: 2. Köhnə protocol client ilə serverə qoşulma qəbul edilmir.

Wiki mənbəyi əsas repoda docs/wiki qovluğudur. Mənbəyə keçidlər nəşr zamanı 0.2.2 teqinə bağlanır; Wiki tarixçəsi əsas Git tarixçəsindən ayrıdır.

[README](https://github.com/MuradoffTehmez/NaxcivanCS/blob/0.2.2/README.md) · [Buraxılış qeydləri](https://github.com/MuradoffTehmez/NaxcivanCS/blob/0.2.2/docs/RELEASE-0.2.2.md) · [Məlum problemlər](https://github.com/MuradoffTehmez/NaxcivanCS/blob/0.2.2/docs/KNOWN_ISSUES.md)
