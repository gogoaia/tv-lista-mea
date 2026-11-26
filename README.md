name: Actualizare Lista TV

on:
  schedule:
    - cron: '0 */6 * * *' # Ruleaza automat la fiecare 6 ore
  workflow_dispatch:       # Iti permite sa il pornesti si tu manual oricand

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Descarca si filtreaza canalele
        run: |
          python3 -c '
          import urllib.request

          # 1. Sursele de unde se iau canalele actualizate
          surse = [https://pastebin.com/0PSBEdsd
             
          ]

          # 2. Cuvinte cheie pentru canalele pe care vrei sa le pastrezi
          canale_dorite = ["TVR", "Pro TV", "Antena", "Romania TV", "Realitatea", "BBC", "Sky News", "DW", "NASA", "RAI", "ARTE", "ZDF"]

          rezultat = ["#EXTM3U url-tvg=\"https://epgshare01.online\""]
          vazute = set()

          for url in surse:
              try:
                  linii = urllib.request.urlopen(url).read().decode("utf-8", errors="ignore").splitlines()
                  for i in range(len(linii)):
                      if linii[i].startswith("#EXTINF"):
                          info = linii[i]
                          if any(cuvant.lower() in info.lower() for cuvant in canale_dorite):
                              if i + 1 < len(linii) and linii[i+1].startswith("http"):
                                  stream = linii[i+1].strip()
                                  if stream not in vazute:
                                      vazute.add(stream)
                                      rezultat.append(info)
                                      rezultat.append(stream)
              except Exception as e:
                  print("Eroare la sursa:", url, e)

          with open("lista_mea.m3u", "w", encoding="utf-8") as f:
              f.write("\n".join(rezultat))
          '

      - name: Salveaza lista actualizata
        run: |
          git config user.name "GitHub Action"
          git config user.email "action@github.com"
          git add lista_mea.m3u
          git commit -m "Actualizare automata canale" || exit 0
          git push
