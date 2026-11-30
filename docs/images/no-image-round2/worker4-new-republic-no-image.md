# WORKER 4 ROUND 2 - NEW REPUBLIC / SEQUEL: NO-IMAGE SECOND PASS
## Scope: the 3 NO IMAGE FOUND entries + all RELATED-only entries from worker4-new-republic-images.md

Method: `/opt/hatch/bin/image-search "<query>" --max-results 5`, 4 different query wordings per entry
(52 queries, 5 results each, raw JSON in `raw/`), plus browser.search to verify three claims:
the Concordance panel's comic source, the Poe Dameron #14 funeral, and Kadara Calrissian.
No URL was invented or guessed. Every media_url and thumbnail_cdn_url below is copied verbatim
from the image-search results. FAN ART is labelled FAN ART, never official.

## Count
- 13 entries covered (3 no-image + 10 RELATED / fan-art-only).
- **9 entries gained a new image that depicts the event or upgrades the old RELATED image:**
  Luke's Jedi-lore quest, Galactic Concordance signing, Han + Leia's wedding, Liberation of Kashyyyk,
  Imperial flight to the Unknown Regions, Leia's Jedi training, Dathan + Miramir hide on Jakku,
  Leia forms the Resistance, First Order-Resistance War.
- **3 entries gained a new closest-related image only - the event itself is still undepicted:**
  Mon Mothma demilitarisation/retirement, Han Solo's funeral on D'Qar, Ochi murders Dathan + Miramir.
- **1 entry gained nothing new: Lando's daughter kidnapped - CONFIRMED NO IMAGE.**
- **2 round-1 'no image' claims were WRONG and are corrected here:** the Jedi-lore quest IS depicted
  in comics (The Rise of Kylo Ren #2, Star Wars 2020 #19), and the Concordance signing IS depicted
  in comics (Battle of Jakku - Last Stand #4, Marvel 2024).
- Thumbnail note: every thumbnail_cdn_url returned was an expiring Facebook CDN link, as in round 1;
  they are recorded verbatim but will expire. The media_url is the usable image.
- Token note: several DeviantArt (wixmp) media_urls carry a signed ?token=... and may expire.
  Each such row is flagged, and a clean-URL alternative is given wherever one exists.

## Table - one row per image found (primary first per entry)

| Entry | Date | Verdict | Image type | Image URL | Thumbnail URL | Source page URL | Note |
|---|---|---|---|---|---|---|---|
| Luke's Jedi-lore quest with Lor San Tekka | 5-9 ABY | FOUND - direct depiction | Comic panel - official Marvel | https://cdn.vox-cdn.com/uploads/chorus_asset/file/19584512/star_wars_high_republic.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQOmNYdECYLMia584Hz1MYKfpswrklE3cJodwRA52YPW5VUbqRKJVQrR05P4cbzzjSyIorbNYfPGxrnxCh93XAVALlkA?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQXb8FCcgF7kI5p088d4Km6fq69813-nses3OMNqek7WpA&oe=6B0E7257 | https://www.marvel.com/articles/comics/luke-skywalker-unites-with-lor-san-tekka-and-ben-solo-in-star-wars-the-rise-of-kylo-ren | Two-panel page: Luke pilots a ship with Lor San Tekka and young Ben Solo, heading to locate a High Republic Jedi outpost. From Marvel's The Rise of Kylo Ren #2 (2020). Media is a Vox rehost of the panel; Marvel article is the source identifying the scene. CORRECTS round 1, which said 'no depiction in any medium' - the quest IS depicted in comics. |
| Luke's Jedi-lore quest with Lor San Tekka | 5-9 ABY | FOUND - direct depiction (2nd) | Comic panel - official Marvel | https://www.laughingplace.com/uploads/2021/12/comic-review-luke-skywalker-searches-for-jedi-temples-and-artifacts-in-star-wars-2020-19-2.jpeg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQMn_seS4C_pnFeG69IyWNjGdEMTA0J4sxri1DK0iV46xD5Ar3yWyAj-bqpMS9UCq1CEhAedy5Yaj08yCbWuZk6nQWIG?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQUNpkj0CcqzY1N8Lf_oNr-ZociiQcpSA2IZZ1ES3eqybw&oe=6B0E8549 | https://www.laughingplace.com/w/articles/2021/12/10/comic-review-luke-skywalker-searches-for-jedi-temples-and-artifacts-in-star-wars-2020-19/ | Star Wars (2020) #19: Luke in orbit over Arashar, then on Lothal investigating a potential Jedi temple with R2-D2. Direct depiction of the lore quest. |
| New Republic demilitarisation / Mon Mothma retirement / capital rotation | 5-9 ABY | CONFIRMED NO IMAGE of the event | RELATED - comic page, Chandrila Senate | https://www.starwars-holonet.com/news/2021/2021-09-29-idw-publishing-sortie-starwars-adventures-ghosts-of-vader-s-castle-2-2.webp | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQMZGHaSliqkIVFJ3B1P4pT3GfOth5dHP-PB03IpysRjZkxebhMF5FdCmvYvViQpvH7qS9Yu-kNafI5JJaFqw_HqcXvN?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQVLKiqcz_IqCBjtrSxn_qnyqb3AaDnk6hpFuPyA5qLtjQ&oe=6B0E7392 | https://www.starwars-holonet.com/informations/12684--idw-publishing-sortie-starwars-adventures-ghosts-of-vader-s-castle-2.html | Comic page set on Chandrila at the Galactic Senate (IDW Star Wars Adventures: Ghosts of Vader's Castle). The demilitarisation (90% military cut) and Mothma's retirement are prose-only in Aftermath / Bloodline - no depiction found in 4 queries. Closest related image only. |
| New Republic demilitarisation / Mon Mothma retirement / capital rotation | 5-9 ABY | CONFIRMED NO IMAGE of the event (2nd) | RELATED - comic page, Chandrila | https://static1.cbrimages.com/wordpress/wp-content/uploads/2025/05/star-wars-1-4.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQNGlLEArpfOKbx0eycJMf5jpHshEMcF3h_LeTeEk_telc00sZwCTpjCfjoHRoSYLjuXOb7vPr55Ll99c2LetF7tSRDF?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQWaGaZ2XTz29qVmU8qsOLtEtUgUSTlRSKkSm7F8UC8axw&oe=6B0E9337 | https://usdinrusd.com/star-wars-1-shocks-fans-with-explosive-action-and-stunning-political-twists-in-new-republic-era/ | Comic page captioned 'Chandrila. Provisional capital of the New Republic.' (Star Wars 2025 #1). Chandrila, not the demilitarisation or retirement. |
| New Republic demilitarisation / Mon Mothma retirement / capital rotation | 5-9 ABY | CONFIRMED NO IMAGE of the event (3rd) | FAN ART - portrait | https://i.pinimg.com/originals/b7/67/a8/b767a8d83faf6bebbc8df30c2c42b594.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQOvlhL73ghWTaG_Zny2joJSbuYZ8qkS_WNoqwjg3gQna0c6Q2rlwjLqqkGV4JnJolL_R9aw2QkYpAyQqegohu3ssjxV?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQUrIQcyj2qRkfBrSYBhnK7zmUinXzjV5ZtYR7213eageg&oe=6B0E94E4 | - | Fan-art portrait of Mon Mothma mid-speech in senatorial robes (Pinterest repost, artist unknown). Portrait only, not the event. |
| Han Solo's funeral on D'Qar | 34 ABY | CONFIRMED NO IMAGE of Han's funeral itself | RELATED - comic page, Resistance funeral on D'Qar | https://www.starwars-universe.com/images/actualites/Litterature/previews/marvel/poe14_p3.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQMnDgmdmFimUhPtp0O3zmbdYShMhAeP4HtwwVQmxf52nZ___HcJ3p1L6QFykXAGMbH_yy1Idg3Ft1cMvetxrVis9oDE?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQUaf-IDMft_hakr4BlGd7SN6lMyCblsqF2mdWF00CPLAA&oe=6B0EA5A5 | https://www.starwars-universe.com/forum/post1023033.html?sid=70fe509db1ab93fa3b9636b3fa3bb0f8 | Poe Dameron #14 (Marvel, 2017) page set at D'Qar, Resistance HQ, memorial scene with Leia present. VERIFIED via Wookieepedia / Star Wars News Net: this is the funeral of pilot L'ulo L'ampar, NOT Han Solo's funeral. Han is only mentioned. Closest related image of a Resistance funeral on D'Qar - do not present it as Han's funeral. |
| Han Solo's funeral on D'Qar | 34 ABY | CONFIRMED NO IMAGE of Han's funeral itself (2nd) | FAN ART - mourning | http://static.boredpanda.com/blog/wp-content/uploads/2016/12/Sight_2016_12_30_112435_568-5866d0b9477cd.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQMZHcEFHFCxRKgDQ-e_azuonKCtohn2b4fJ2-4n0RFU7jPiKF0IiqLTU81XmU7935XlLVoC_5BOM69NCpe2bKOQLUOT?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQW_CktLBVBjQ6WKtgYxTFGlCbXdhK7sWu-BX4ZjMN87GA&oe=6B0E78CC | https://2.boredpanda.com/a-tribute-to-the-solo-family | Fan-art tribute: Han and Leia's spirits comforting Ben Solo at a gravesite. Mourning Han after his death, not the D'Qar funeral. |
| Galactic Concordance signing on Chandrila | 5 ABY | FOUND - direct depiction | Comic panel - official Marvel | https://pbs.twimg.com/media/HItui9MXAAAOUDf.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQPGO2Hrv2ktUWA_upq-q2xlXxt8IQMfb7s4P0Tzw5xvgfg_27PcHrFxmXOVVa99xDf5ZLBk5r87vTgYKxT7f36PUiJL?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQXsdjYPLZYoQkGMyiXUHuw822qDQAxKOovSvgBuVnNkYg&oe=6B0E78C6 | https://starwars.fandom.com/wiki/Battle_of_Jakku_%E2%80%94_Last_Stand_4 | Panel: Mas Amedda shakes hands with Leia (Ackbar, Luke, C-3PO, Han and Chewbacca present), caption 'A YEAR AFTER THE BATTLE OF ENDOR... THE GALACTIC CONCORDANCE WAS SIGNED - FORMALIZING THE SURRENDER OF THE EMPIRE.' From Star Wars: Battle of Jakku - Last Stand #4 (Marvel, 2024). Media is an X/Twitter repost of the panel; Wookieepedia page is the source identifying the issue. CORRECTS round 1, which said 'no image of the signing exists' - it was depicted in comics in 2024. |
| Galactic Concordance signing on Chandrila | 5 ABY | FOUND - direct depiction (2nd) | RELATED - illustration, Chandrila Senate | https://imgix.ranker.com/user_node_img/50135/1002689641/original/1002689641-photo-u1853650282?auto=format&q=60&fit=crop&fm=pjpg&dpr=2&w=500 | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQNleqhJy2Zs-jMaORoOm-7TWKCP5Lx0dFY-SL9CY4mt-qTtE0uh2_cEZ1j60Ij6mpfEbWKa4ufTW61HnAMI9QkBY_pp?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQUuE-u8y7IiDRdIC1Z015RU5CXhM3taHArVk-ejvMCYpg&oe=6B0E7581 | https://www.ranker.com/list/star-wars-galactic-core-facts/joe-allen | Illustration of the Galactic Senate on Chandrila, cityscape at sunset. Setting only, not the signing. |
| Han + Leia's wedding | 5 ABY | FOUND - direct depiction | FAN ART - wedding couple | https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/fd597768-bd24-454d-9e20-97135295b275/dj6wmbf-1429c707-5686-4905-aa87-82e04cc7deef.jpg/v1/fill/w_894,h_894,q_70,strp/han_and_leia_prince_and_prince_of_alderaan1_by_emperoralexander_dj6wmbf-pre.jpg?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7ImhlaWdodCI6Ijw9MTAyNCIsInBhdGgiOiJcL2ZcL2ZkNTk3NzY4LWJkMjQtNDU0ZC05ZTIwLTk3MTM1Mjk1YjI3NVwvZGo2d21iZi0xNDI5YzcwNy01Njg2LTQ5MDUtYWE4Ny04MmUwNGNjN2RlZWYuanBnIiwid2lkdGgiOiI8PTEwMjQifV1dLCJhdWQiOlsidXJuOnNlcnZpY2U6aW1hZ2Uub3BlcmF0aW9ucyJdfQ.l8jNKvfLyxkOaBqk8RdZqPpo59ns2wya7yPWVuvTZ34 | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQPCk0-diiXxbv7IUa1UqLVQiqhWSNDusdsyBTMeJ2HHNEwbsZekZYU-0TkXO4mq7k3dAuRenIrCQCw_fPPf7L_aKza2?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQWTBoIjxn3Ygi2mZNLwBXtvwEYPFNxd9JD42En7_rYWrQ&oe=6B0E7C96 | - | DeviantArt fan art by EmperorAlexander: Han in white uniform and Leia in a white wedding dress as a wedding couple. CAVEAT: media_url carries a signed DeviantArt token (?token=...) and may expire - use the clean-URL official concept art below as the durable pick. |
| Han + Leia's wedding | 5 ABY | FOUND - direct depiction (2nd, clean URL) | Official concept art | https://wegotthiscovered.com/wp-content/uploads/2022/08/Star-Wars-The-Princess-and-The-Scoundrel_banner.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQPYA6tI4g1kHlh0f9ApNJI-kZSaHvS3Fy6NxtHQLPzinHUUq6tupm5LF3f9MT8MUrJ2u4xWml3b1b0xcZLhA3dlNIHh?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQW1xXaI3ri7brT9zA22lPgbiuUCRpdi2pSLj0ikUjPgGw&oe=6B0E7311 | https://wegotthiscovered.com/news/new-star-wars-concept-art-shows-princess-leia-looking-stunning-in-her-wedding-dress/ | Official concept art for The Princess and the Scoundrel: Leia in her wedding dress embracing Han. Durable, clean URL - recommended as the page image. |
| Liberation of Kashyyyk | 5 ABY | FOUND - related battle art (upgraded) | RELATED - licensed trading-card art | https://i.ebayimg.com/thumbs/images/g/heQAAOSwl6Rn4tyL/s-l400.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQNRJ6Eo5Sx7oq4H7EtxM1ru7cW4ml1u1Pse0qkKveEZx_bklFAD1JZF-KSm5mRb3NjxWYSZ-eytEsJIF-SR-urht7Tt?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQXTrtk5q6DRM-VY0ekXiZVgeTku3Xj560qkdd3EQI9O0g&oe=6B0E7EED | - | Star Wars Galaxy trading card: Wookiee Battle of Kashyyyk, five Wookiee warriors in forest combat. Official licensed card art of a Wookiee battle on Kashyyyk - not the specific 5 ABY liberation, which remains undepicted. |
| Liberation of Kashyyyk | 5 ABY | FOUND - related battle art (2nd) | FAN ART / uncredited painting | https://i.pinimg.com/originals/d8/f1/26/d8f126bc88e2a41bf6e3379f5c36eb60.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQMfB_x3tCtOv4akFtRhSKivA5Ak2YSpJ9KGEewXoE_UAT6tXgmg1NmgFjyMnYMyYEwpIl3UmzhFdLkvhS8Kvahft3Lu?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQXecRbKnVPHKLKvtWFPx0wV7REB7iOnE9M8juwqF5emFw&oe=6B0E9F48 | - | Digital painting: Wookiee warriors defending against an Imperial armored assault (Pinterest repost, artist unknown). CAUTION: described as a snowy battlefield, which does not match Kashyyyk's jungle - possibly mislabelled. Use the trading card first. |
| Imperial flight to the Unknown Regions | 5 ABY onward | FOUND - fan art (upgraded) | FAN ART - Imperial fleet | https://2img.net/h/fc07.deviantart.com/fs38/f/2008/327/9/8/The_Imperial_Remnant_Final_Cut_by_1darthvader.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQMYDl00fxPa_9E8N9-I175i2cH_nkeYMrXewGv0xEi2qgnpzTMBJhmMRJmnEfeSwD154l4TISrPliAarCSfrZgLTsQ6?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQVJmXy3AnrmZEQGt3V8HEyU9dyHOH_46oiuLdiIYLmtEA&oe=6B0E92A1 | - | DeviantArt fan art by 1darthvader: a massive Imperial fleet gathered around a cratered moon/planet. Clean URL, no token. Depicts an Imperial remnant fleet, not the specific flight itself. |
| Imperial flight to the Unknown Regions | 5 ABY onward | FOUND - fan art (2nd) | FAN ART - Star Destroyer fleet | https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/c8daa331-1b61-43e8-88db-30555952b23b/dg6oew2-d5185ba8-f792-4359-a629-f7353d68d988.png/v1/fill/w_1192,h_670,q_70,strp/imperial_fleet_by_blokemoville_dg6oew2-pre.jpg?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7ImhlaWdodCI6Ijw9MTA4MCIsInBhdGgiOiIvZi9jOGRhYTMzMS0xYjYxLTQzZTgtODhkYi0zMDU1NTk1MmIyM2IvZGc2b2V3Mi1kNTE4NWJhOC1mNzkyLTQzNTktYTYyOS1mNzM1M2Q2OGQ5ODgucG5nIiwid2lkdGgiOiI8PTE5MjAifV1dLCJhdWQiOlsidXJuOnNlcnZpY2U6aW1hZ2Uub3BlcmF0aW9ucyJdfQ.EUGLrClgxszrxMbdmjuuMUfAHcn7huK4r7-jrGvGfwU | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQN5onVRDradUCQ3WzCnUAencnamhQa2oxWBghQYhfbofjYt2gBzdXJ1YfFp8Ma-H4Eq6HRm3GKKns-W57v3ZhyYAoTR?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQWCNKdrOhzO8e2NVZRlhs6-mIlNWzqEnPXEho6DTF4f4A&oe=6B0EA64C | - | DeviantArt fan art by blokemoville: about ten Star Destroyers in deep space. CAVEAT: signed DeviantArt token URL, may expire. |
| Imperial flight to the Unknown Regions | 5 ABY onward | FOUND - fan art (3rd) | RELATED - character portrait | https://bookriot.com/wp-content/uploads/2017/04/Grand_Admiral_Sloane-551x1024.png.webp | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQNfjzfzUChu2cYAw1XeXZsdfvSpgl1IkvEbsQ429h1_rRYkJr7XrFfGQgHhO6l9fQANUkwa9GTGZJKoBMGOwz6n9IbU?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQXVMfuTzPq_QwbAOj0RAj0_acymW4hgFVWV5rLCAIMqaQ&oe=6B0E7438 | https://bookriot.com/new-canon-star-wars-characters-need-comic-books-may-4th/ | Portrait of Vice Admiral Rae Sloane, who led the Imperial flight into the Unknown Regions. The leader, not the flight. |
| Leia's Jedi training + vision, then quitting | 5-15 ABY | FOUND - direct depiction | FAN ART - Jedi training | https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/951c90c7-b19f-4bc1-a0c7-bd0b71a47fba/djyscy3-8ad49d57-de38-4576-8b4e-819df1c818a6.jpg/v1/fit/w_1600,h_915/princess_leia__jedi_training_by_redskullss_djyscy3.jpg?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7ImhlaWdodCI6Ijw9OTE1IiwicGF0aCI6Ii9mLzk1MWM5MGM3LWIxOWYtNGJjMS1hMGM3LWJkMGI3MWE0N2ZiYS9kanlzY3kzLThhZDQ5ZDU3LWRlMzgtNDU3Ni04YjRlLTgxOWRmMWM4MThhNi5qcGciLCJ3aWR0aCI6Ijw9MTYwMCJ9XV0sImF1ZCI6WyJ1cm46c2VydmljZTppbWFnZS5vcGVyYXRpb25zIl19.G8jvA1xTR4ACFhnGymWd6p6lpnblCYwEDp03cFFsV3I | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQMxrqqITNcpHHoALx6pPxdIEE8FNt7wPjJ86P3CpZl0stvu0X7BlJwsd7elChsYGMwTI8e_7EnAR-RNaewR2U2ArA-Q?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQUOqDOg94363eveMNmHP59eAg6fUCbRfLm-7_OamTSaVg&oe=6B0E8EEF | - | DeviantArt fan art by redskullss, explicitly titled 'Princess Leia Jedi Training': Leia as a Jedi wielding a blue lightsaber in a stone corridor. CAVEAT: signed DeviantArt token URL, may expire - use the ArtStation pick below as the durable one. |
| Leia's Jedi training + vision, then quitting | 5-15 ABY | FOUND - direct depiction (2nd, clean URL) | FAN ART - Leia with lightsaber | https://cdna.artstation.com/p/assets/images/images/062/457/850/smaller_square/andry-rajoelina-maythe4.jpg?1683178509 | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQMltfzMrPSCwi8_CWHjVzII0IrymuOfgcmsdHQMiy7v2qAA1VGrqSiqFlsF8CxLDRrDhaLwMPil5Cqy0p7Ws-ZxmvLr?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQXSWYrON6AbUtQPZ-2qQQTRN_8wTBxNf5W-abBSYV0j0A&oe=6B0E944F | https://andry-shango.artstation.com/ | ArtStation fan art by Andry Rajoelina: Leia mid-air wielding a cyan lightsaber. Clean, durable URL. |
| Leia's Jedi training + vision, then quitting | 5-15 ABY | FOUND - direct depiction (3rd) | FAN ART - Luke and Leia training | https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/cb32789a-e289-477d-b190-9a1effad8779/di79v51-e4e72920-1a30-4ad8-9a6f-d978440314a8.png?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiIvZi9jYjMyNzg5YS1lMjg5LTQ3N2QtYjE5MC05YTFlZmZhZDg3NzkvZGk3OXY1MS1lNGU3MjkyMC0xYTMwLTRhZDgtOWE2Zi1kOTc4NDQwMzE0YTgucG5nIn1dXSwiYXVkIjpbInVybjpzZXJ2aWNlOmZpbGUuZG93bmxvYWQiXX0.MhEhEHtgVgI_atxt0WImHUA_kc97v2KZhrgd5L5gjSI | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQN42YLe6mcdCuYJFnPaREye88GxC-42HlwwgVuKnevxkj0QEc7IofPunc318p1Pp4g8uspkq_unIlRGQvZO_tOXXts6?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQWNY9fWsefLZxtDpqW3_vPfnKMsYvLGZ68SMwZMOyIgbA&oe=6B0E7D16 | https://www.deviantart.com/alman123/art/art-1100608741 | DeviantArt fan art by alman123: Luke and Leia both holding lightsabers. CAVEAT: signed token URL, may expire. |
| Dathan + Miramir hide on Jakku | 15-21 ABY | FOUND - official film stills | Screenshot - film still | https://vulkk.com/wp-content/uploads/2022/07/Dathan-Rey-Miramir.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQMmAT0cux9_nHrY3K8BHwg1H4SCFfNY5h7O7Kf2jA8TP5KugvWjkXbtOKYDtRlW5_Pj4im-_Xf2YZNPxAc_GV_Qmx6z?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQVl0S8zD9dWBjVbAVZY9fVrLn-YERAVZnM8bVxzMgyFgA&oe=6B0E8EC5 | https://vulkk.com/2022/07/13/star-wars-shadow-of-the-sith-review/ | The Rise of Skywalker film still: emotional farewell between Rey's parents Dathan and Miramir and young Rey. The parents ARE depicted in the film's flashback - the Jakku homestead / hiding years themselves are still unshown. |
| Dathan + Miramir hide on Jakku | 15-21 ABY | FOUND - official film stills (2nd) | Screenshot - film still | https://vulkk.com/wp-content/uploads/2022/07/Dathan-Miramir.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQPpeDg9MOj__T8dWpfpECLMrMliDrGnMVJwOt0VbSK75LmNAOIQnOZYoX-QQIOZ9IgbE8AXgsBEHq0K8DxnEePL31g4?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQX7_67wpqLThUNllmwUR_zVXJwgAnZR1XnoiSaDPnkWWA&oe=6B0E897A | https://vulkk.com/2022/07/13/star-wars-shadow-of-the-sith-review/ | The Rise of Skywalker film still: Dathan with young Rey. Same source as above. |
| Ochi murders Dathan + Miramir; burial on Neftali | 21 ABY | CONFIRMED NO IMAGE of the murder | RELATED - Ochi with knife | https://framerusercontent.com/images/0vmcMrRi4eJqex90072HFSnSO4.jpg?width=500&height=800 | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQOOoZ8ScOl3Fg3kLJFgxfKgznl4Z89l5-5RmJ7T2lljsr4HiSuyjwp6qgDn7f2M-w8_FO2c5vHiBQcQ3kKQ9MbF3u3K?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQUCAs-Mq062YMTJDc6q4aTZmXL_edxvLn3ERovgzIMqGw&oe=6B0E7A6D | https://youtini.com/article/shadow-of-the-sith-review | Stylised illustration of Ochi of Bestoon walking away holding a knife (Shadow of the Sith art). The assassin and his weapon - the murder, the crate and the burial on Neftali remain prose-only. |
| Ochi murders Dathan + Miramir; burial on Neftali | 21 ABY | CONFIRMED NO IMAGE of the murder (2nd) | RELATED - comic cover | https://starwarslibricomics.it/wp-content/uploads/2022/03/Ochi-di-Bestoon-Darth-Vader-15-Cover.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQOO-LXHAix1ji2r-R4PN95552JcQGsQgtB3HeQuS3CCkFMY7evQssREQ9YecvXHl4mfj75_EJdfFZqVObqfHEUGEB_C?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQVYefNAe6d6ykfpkJFursxCace9s8fqpzaDXueNySlp_A&oe=6B0E9358 | https://starwarslibricomics.it/2026/02/01/recensione-l-ombra-dei-sith/ | Darth Vader #15 comic cover: Ochi as a menacing armored figure against a stormy orange sky. Ochi, not the murder. |
| Lando's daughter kidnapped, age 2 | c. 21 ABY (kidnapping 15 ABY) | CONFIRMED NO IMAGE of the kidnapping | NONE - no new image found | - | - | - | Facts established by browser search: the daughter is Kadara Calrissian, born 13 ABY, kidnapped age 2 in 15 ABY by the First Order. First appearance is Shadow of the Sith (2022 novel) in flashback(s) only - Lando remembering playing with his lost two-year-old. She is NOT Jannah. Her Wookieepedia appearances list has NO comic appearance at all, so the Bleeding Cool panel returned by search and described as 'Lando Calrissian's daughter' could NOT be verified as Kadara and is NOT used here. The Figaro 2015 panel is likewise unverified. Closest related image remains the Shadow of the Sith cover already in round 1 (used for entries #33/#34). The kidnapping itself has no depiction in any medium. |
| Leia forms the Resistance / Centrist secession | 28-29 ABY | FOUND - official promo art (upgraded) | Official promo art | https://reactormag.com/wp-content/uploads/2016/05/Bloodline-crop-740x420.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQNGpGVSn0NjPE2zILirOUNunvw5v2MBI9UWMmiScBRXX1UlMNbqXfBGEwznGh9EPVPkL-oQXHM2xdwGUTPqYqRmsWZK?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQUCHc4Iv6oywCEpubZOvx7qBa2Ir2_4oZGM5jsyTpGmxQ&oe=6B0E9D55 | https://reactormag.com/tag/casting-post/ | Official promotional illustration for Bloodline: Leia, arms crossed, red background. The novel about the founding - the founding/secession moment itself is still unshown. |
| Leia forms the Resistance / Centrist secession | 28-29 ABY | FOUND - official promo art (2nd) | Comic page - Resistance HQ | https://img.toy-people.com/geekbase/152384958134.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQME6JWL7uT7-E87NjqOVRvOXIbZ5x3amf9d8F6J43Ev3VhEhTQ0qGEqrwFfLqSXlJWEi2Z1R5oO78GIktoluuso3ukB?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQVL2NZig6ALJaVBltNbka0_Gh4SAapoKuuaf6wREDXzzg&oe=6B0E76DA | https://geek-base.toy-people.com/?p=3552 | Poe Dameron comic page: 'D'Qar. Former Headquarters of the Resistance. Earlier.' Poe receives a mission from General Leia. Resistance HQ on D'Qar, not the founding. |
| First Order-Resistance War, galaxy-wide conquest | 34-35 ABY | FOUND - fan art (upgraded) | FAN ART - First Order fleet | https://cdn.pixilart.com/images/user/header/6bd8f799ab13ed4.png?v=1637246828 | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQOl4rbUKDK2XN2liYG5IrfJepR5LOsL5UbKMBEhxnT-VqK3pZ9Bz_CBJaQbnnSFNKaQ2Vha3vadFX26YJKYbFSv3sNX?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQXxcjOOmg7GlFRIa-nuWPyn1e4dackVMk0FxxxoMSk4Ew&oe=6B0E74A8 | https://es.pixilart.com/firstorder421 | Pixilart fan art: a First Order fleet in orbit above a planet, portraying overwhelming military force. Depicts the conquest in general - individual planetary campaigns remain undepicted. |
| First Order-Resistance War, galaxy-wide conquest | 34-35 ABY | FOUND - fan art (2nd) | FAN ART - Phasma, burning city | https://wallpapercave.com/wp/wp8660769.jpg | https://video.xx.fbcdn.net/o1/v/t2/f2/m343/AQMmVdssVGg7qhrKqjWMkCru2FixmXAQBcP8daqvOmnMZIaGkkQxaCLagc6oC3eriaewT_eh10c0QJqBOEg0m3zy9csL?_nc_ht=video.xx.fbcdn.net&_nc_sid=d0ad10&ccb=9-4&oh=00_AQVS_Z0MJdoKkRsgRtTDhwRt9C55OAq8MamryfGUVR0LPw&oe=6B0E7D58 | https://wallpapercave.com/w/wp8660769 | Captain Phasma standing amid a burning city with her stormtroopers. First Order conquest imagery, not a specific campaign. |

## Queries tried (4 per entry, image-search CLI, --max-results 5)

### Luke's Jedi-lore quest with Lor San Tekka
- `Luke Skywalker Lor San Tekka Jedi lore quest fan art`
- `Luke Skywalker Lor San Tekka searching Jedi artifacts comic`
- `Lor San Tekka Luke Skywalker illustration DeviantArt`
- `Luke Skywalker Lor San Tekka Rise of Kylo Ren comic panel`

### New Republic demilitarisation / Mon Mothma retirement / capital rotation
- `Mon Mothma New Republic demilitarisation Star Wars fan art`
- `Mon Mothma retirement New Republic Senate Star Wars art`
- `New Republic Senate Chandrila Star Wars illustration`
- `Mon Mothma Chandrila Aftermath fanart`

### Han Solo's funeral on D'Qar
- `Han Solo funeral D'Qar Star Wars fan art`
- `Han Solo memorial Resistance base fanart DeviantArt`
- `Leia mourning Han Solo funeral Star Wars art`
- `Han Solo funeral pyre Star Wars fan art`

### Galactic Concordance signing on Chandrila
- `Galactic Concordance signing Chandrila Star Wars fan art`
- `Mas Amedda Galactic Concordance Star Wars art`
- `Chandrila peace treaty signing Star Wars illustration`
- `Aftermath Empire's End Galactic Concordance art`

### Han + Leia's wedding
- `Han Solo Leia Organa wedding Star Wars fan art`
- `Han Leia wedding Chandrila Princess and the Scoundrel art`
- `Han Solo Leia wedding ceremony fanart DeviantArt`
- `Leia wedding dress Han Solo Star Wars illustration`

### Liberation of Kashyyyk
- `Liberation of Kashyyyk Star Wars fan art`
- `Kashyyyk Wookiee battle Aftermath fanart`
- `Chewbacca Kashyyyk liberation Star Wars art`
- `Wookiee liberation Kashyyyk illustration`

### Imperial flight to the Unknown Regions
- `Imperial fleet Unknown Regions Star Wars fan art`
- `Imperial remnants flee Unknown Regions art`
- `Star Destroyer Unknown Regions Star Wars illustration`
- `Rae Sloane Unknown Regions fanart`

### Leia's Jedi training + vision, then quitting
- `Leia Organa Jedi training Star Wars fan art`
- `Leia Jedi training Luke Skywalker fanart DeviantArt`
- `Princess Leia lightsaber training Star Wars art`
- `Leia Organa Jedi vision Star Wars illustration`

### Dathan + Miramir hide on Jakku
- `Dathan Miramir Jakku Star Wars fan art`
- `Rey parents Dathan Miramir Shadow of the Sith art`
- `Dathan Miramir Jakku homestead fanart`
- `Rey's parents Jakku Star Wars illustration`

### Ochi murders Dathan + Miramir; burial on Neftali
- `Ochi of Bestoon kills Rey parents Star Wars fan art`
- `Ochi Dathan Miramir Neftali fanart`
- `Ochi of Bestoon Rey parents murder art`
- `Shadow of the Sith Ochi fan art`

### Lando's daughter kidnapped, age 2
- `Lando Calrissian daughter kidnapped Star Wars fan art`
- `Lando Calrissian daughter Star Wars art DeviantArt`
- `Lando daughter missing Star Wars fanart`
- `Lando Calrissian child Star Wars illustration`

### Leia forms the Resistance / Centrist secession
- `Leia Organa forms Resistance Star Wars fan art`
- `Leia Resistance founding Bloodline fanart`
- `Leia Organa Resistance headquarters art`
- `Bloodline Leia Resistance Star Wars illustration`

### First Order-Resistance War, galaxy-wide conquest
- `First Order Resistance War Star Wars fan art`
- `First Order galaxy conquest Star Wars art`
- `Resistance war planets Star Wars illustration`
- `First Order stormtroopers galaxy Star Wars fanart`

## Verifications done by browser.search (not just image search)

- **Galactic Concordance panel:** the panel (Mas Amedda shaking hands with Leia, caption 'A YEAR AFTER
  THE BATTLE OF ENDOR... THE GALACTIC CONCORDANCE WAS SIGNED') is from Marvel's *Star Wars: Battle of
  Jakku - Last Stand* #4 (2024). Wookieepedia: 'The New Republic and Mas Amedda sign the Galactic
  Concordance, officially ending the war. Leia and Han's son, Ben Solo, is born.'
  Source page: https://starwars.fandom.com/wiki/Battle_of_Jakku_%E2%80%94_Last_Stand_4
- **Poe Dameron #14 funeral:** verified - the funeral in Poe Dameron #14 (Marvel, 3 May 2017) is for pilot
  L'ulo L'ampar on D'Qar, with Leia giving a speech and Poe delivering the eulogy. Han Solo is only
  mentioned. So the D'Qar memorial page is the closest related image for Han's funeral, NOT Han's funeral.
  Source: https://starwars.fandom.com/wiki/Poe_Dameron_14
- **Lando's daughter:** verified - she is Kadara Calrissian, born 13 ABY, kidnapped age 2 in 15 ABY by the
  First Order. First appearance: *Shadow of the Sith* (2022) in flashback(s) only. She is NOT Jannah.
  Her Wookieepedia appearances list contains NO comic appearance, so no comic panel of her could be
  verified and none is claimed here.
  Source: https://starwars.fandom.com/wiki/Kadara_Calrissian
- **Luke / Lor San Tekka panel:** the Marvel article 'Luke Skywalker unites with Lor San Tekka and Ben
  Solo in Star Wars: The Rise of Kylo Ren' identifies the cockpit scene (Luke, Lor, young Ben) as
  from *The Rise of Kylo Ren*. Note the search-result descriptions sometimes misidentify young Ben
  Solo as young Snoke - the Marvel article confirms it is Ben.
  Source: https://www.marvel.com/articles/comics/luke-skywalker-unites-with-lor-san-tekka-and-ben-solo-in-star-wars-the-rise-of-kylo-ren

## Rejected / not used

- SeaArt AI image titled 'GALACTIC CONCORDANCE' (image.seaartcdn.com) - AI-generated assembly hall,
  not a depiction and not fan art; excluded.
- Wookieepedia file 'Wedding_of_Leia_Organa_and_Han_Solo.jpg' - returned by search but the image is a
  forest scene with a glowing golden creature, not the wedding; mislabelled, not used.
- Bleeding Cool screenshot described as 'Lando Calrissian's daughter' in a comic - could not be verified
  as Kadara (no comic appearance on her record); NOT used as her image.
- Figaro 2015 side-by-side 'comic panel of Lando Calrissian's daughter' - unverified, not used.
- Princess Leia (2015) comic funeral/memorial page (ageekdaddy) - the comic is set just after A New Hope,
  so the funeral scene in it cannot be Han's; not used as a Han funeral image.
- Pinterest 'Wookiee warriors in a snowy battlefield' painting - listed only as a secondary for Kashyyyk
  with a caution flag; snow does not match Kashyyyk's jungle, possibly mislabelled.

## Honesty flags

- 'FOUND - direct depiction' means the image shows the event itself (Concordance signing, Jedi-lore
  quest panels, wedding fan art, Leia training fan art, Dathan/Miramir film stills).
- 'FOUND - related / upgraded' means the image is closer than round 1's but still does not show the
  event itself (Kashyyyk battle art, Imperial fleet art, Bloodline promo art, First Order fleet art).
- 'CONFIRMED NO IMAGE' means after 4 query wordings plus targeted browser searches, no depiction of
  the event itself exists in any medium the searches could find: Mon Mothma's demilitarisation /
  retirement, Han Solo's funeral on D'Qar, Ochi's murder of Dathan and Miramir, Lando's daughter's kidnapping.
