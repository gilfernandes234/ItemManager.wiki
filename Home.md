Welcome to the ItemManager Install/Compiler!


#   ---------- Required ----------

  - Resolution: 1920x1080
  - 8gb Ram
  - Processor Quad-Core
  - Hd: 4gb

```bash
# Instalar dependências
- Python 3.14+

py -m pip install -r requirements.txt

# Executar 
py itemManager.py
```

#   ---------- Folders ----------
```bash/Itemmanager
┌── data/
│ ├── looktype_generator.py
│ ├── monster_generator.py
│ ├── datspr.py
│ ├── spritEditor.py
│ ├── otbReload.py
│ ├── obdHandler.py
│ ├── spriteOptmizer.py
│ └── otbParser.py
├── tools/
│ ├── Converter.py
│ └── ImageUpscale.py
├── assets/
│ ├── xml/
│   ├── mounts.xml
│   ├── outfits.xml
│   ├── monsters.xml
│   └── monsters/
└── Itemmanager.py
```


#   ---------- Build (OPCIONAL) ----------

Use o comando abaixo na raiz do projeto:

```
py -m nuitka ItemManager.py ^
 --onefile ^
 --windows-console-mode=disable ^
 --enable-plugin=pyqt6 ^
 --windows-icon-from-ico="data\icon.ico" ^
 --include-data-dir="data=data"
```


#   ---------- Server-Side/Client-Side ----------

- dat/spr download:
https://downloads.ots.me/data/tibia-clients/dat_and_spr/1098.zip

- Client-side:

Otclient Redemption:
https://github.com/mehah/otclient/releases

Otclient V8:
https://github.com/OTCv8/otclientv8


- Server-side:

Black-Tek:
https://github.com/Black-Tek/BlackTek-Server/releases

The Forgotten Server 1.42:
https://github.com/otland/forgottenserver/releases/tag/v1.4.2