[![DEYStudio pour Windows et Linux, 18 applications à la carte](docs/Apercu.png)](https://deyron023.github.io/DEYStudio/)

# DEYStudio

**Choisissez parmi 18 applications pour dessiner, retoucher des photos ou monter une vidéo.** Le lanceur retrouve vos logiciels installés et vous laisse télécharger les autres séparément. Recherchez un outil par son nom ou par celui d’une application Adobe que vous connaissez déjà.

**[Télécharger pour Linux x86-64](https://github.com/Deyron023/DEYStudio/releases/download/v0.2.1/DEYStudio-0.2.1-Linux-x86_64.AppImage)** · **[Télécharger pour Windows x64](https://github.com/Deyron023/DEYStudio/releases/download/v0.2.0/DEYStudio-0.2-Windows.exe)** · [Notes de version](https://github.com/Deyron023/DEYStudio/releases/tag/v0.2.1)

## Télécharger DEYStudio

| Système | Choisissez un fichier | Prérequis |
| --- | --- | --- |
| Linux | **[AppImage x86_64](https://github.com/Deyron023/DEYStudio/releases/download/v0.2.1/DEYStudio-0.2.1-Linux-x86_64.AppImage)** · [Paquet .deb pour Debian ou Ubuntu](https://github.com/Deyron023/DEYStudio/releases/download/v0.2.1/DEYStudio-0.2.1-Linux.deb) · [ZIP avec JAR, script et guide](https://github.com/Deyron023/DEYStudio/releases/download/v0.2.1/DEYStudio-0.2.1-Linux.zip) | Java 11 ou plus récent avec prise en charge graphique, quel que soit le format |
| Windows | **[EXE autonome](https://github.com/Deyron023/DEYStudio/releases/download/v0.2.0/DEYStudio-0.2-Windows.exe)** · [ZIP avec guide et exemples](https://github.com/Deyron023/DEYStudio/releases/download/v0.2.0/DEYStudio-0.2-Windows.zip) | Windows 10 ou 11 x64 et .NET Framework 4.8 |

DEYStudio est gratuit. **La version 0.2.1 ajoute Linux.** Les deux téléchargements Windows restent ceux de la version 0.2.0. Sous Windows, l’EXE suffit pour commencer. Le ZIP permet de garder le guide, les thèmes et les exemples hors ligne. Les lanceurs sont distribués sans signature numérique. Windows peut afficher un avertissement.

Avant d’ouvrir votre fichier, [vérifiez son empreinte](https://deyron023.github.io/DEYStudio/#verification) avec la [liste SHA-256 commune](https://github.com/Deyron023/DEYStudio/releases/download/v0.2.1/SHA256SUMS.txt).

## Premiers pas sous Linux

1. Vérifiez que vous disposez d’une version graphique de Java 11 ou ultérieure. Pour l’AppImage, autorisez l’exécution dans les propriétés du fichier, puis ouvrez-le. Pour le paquet `.deb`, utilisez l’installateur de votre distribution. Pour le ZIP, extrayez tous les fichiers, ouvrez le terminal dans le dossier contenant le script et exécutez `sh DEYStudio.sh`.
2. Dans **Applications**, recherchez votre logiciel. DEYStudio détecte les programmes natifs et les applications Flatpak. Si le lanceur ne trouve pas un programme natif, choisissez **Localiser…** dans sa fiche.
3. Pour ajouter des applications depuis Flathub, [installez Flatpak](https://flathub.org/fr/setup) si nécessaire. Dans **Téléchargements**, cliquez sur **Installer** ou cochez plusieurs logiciels puis **Installer la sélection**. Relisez la liste et confirmez avec **Télécharger et installer**. DEYStudio ajoute alors Flathub à votre compte si nécessaire et installe les logiciels choisis.
4. Dans la fiche Inkscape, choisissez **Ouvrir avec Graphite** ou **Essayer Horizon.svg** pour découvrir le dessin d’exemple.

**PDFsam Basic** est le seul logiciel du catalogue fourni séparément de Flathub. Sur Linux x86-64, le lanceur télécharge l’archive officielle de la version 6.0.11, vérifie son empreinte SHA-256 et l’extrait avec `tar` et `gzip`. Les 16 paquets Flathub couvrent les 17 autres applications.

**Si FUSE est absent**, vous pouvez extraire et exécuter l’AppImage avec les commandes suivantes. Ouvrez le terminal dans le dossier de téléchargement après avoir [vérifié le fichier](https://deyron023.github.io/DEYStudio/#verification).

```sh
chmod +x DEYStudio-0.2.1-Linux-x86_64.AppImage
./DEYStudio-0.2.1-Linux-x86_64.AppImage --appimage-extract-and-run
```

[![La fiche Inkscape et son profil Graphite dans le lanceur Linux](docs/Linux.png)](docs/Linux.png)

## Premier dessin avec Inkscape sous Windows

1. Ouvrez **Téléchargements**, sélectionnez **Inkscape** et lancez le téléchargement. DEYStudio contrôle l’empreinte du fichier. Cliquez sur **Ajouter au PC**.
2. Dans **Applications**, sélectionnez Inkscape puis **Essayer Horizon.svg**. Si vous avez déjà Inkscape, vous pouvez commencer ici.
3. Masquez le calque **Voilier**, puis réaffichez-le. Utilisez **V** pour sélectionner, **A** pour modifier les nœuds et **P** pour dessiner à la plume.

[![Le dessin Horizon et ses cinq calques dans Inkscape avec Graphite](docs/Inkscape.png)](docs/Inkscape.png)

## Choisir ses applications

| Pour travailler sur… | Logiciels du catalogue |
| --- | --- |
| Photos, illustrations et peinture | GIMP, darktable, digiKam, Inkscape, Krita |
| Montage, animation, 3D et son | Kdenlive, Blender, Natron, OpenToonz, Synfig Studio, Audacity, HandBrake |
| Mise en page, documents et PDF | Scribus, LibreOffice Writer et Draw, Okular, PDFsam Basic, NAPS2 |

Sous Windows, les **18 applications** correspondent à **17 téléchargements**. Writer et Draw partagent LibreOffice. Vous pouvez ajouter des outils plus tard dans **Applications → À ajouter**. Si un programme manque à l’appel, utilisez **Localiser…** dans sa fiche Windows.

<a href="docs/Accueil.png"><img src="docs/Accueil.png" alt="Accueil et recherche dans DEYStudio" width="49%"></a>
<a href="docs/Telechargements.png"><img src="docs/Telechargements.png" alt="Sélection des téléchargements" width="49%"></a>

## Le thème Graphite

Inkscape, GIMP 3 et darktable disposent de profils séparés. Pour retrouver vos préférences, fermez l’éditeur puis choisissez **Ouvrir sans Graphite**. Le catalogue de darktable est distinct. Faites vos premiers essais sur des copies des photos et de leurs fichiers XMP.

Krita et Blender 4.5 disposent de thèmes à importer. Les treize autres outils conservent leurs interfaces natives. [L’audit en cinq chapitres](https://deyron023.github.io/DEYStudio/Audit.html) porte sur les versions Windows. Il détaille les équivalences, les formats et les limites à vérifier sur vos projets.

**[Découvrir DEYStudio](https://deyron023.github.io/DEYStudio/)** · [Guide Linux](LISEZ-MOI-Linux.txt) · [Guide Windows](LISEZ-MOI.txt) · [Notes de version](https://github.com/Deyron023/DEYStudio/releases/tag/v0.2.1)

Ce dépôt public rassemble le site, les illustrations et la documentation. Le code source du lanceur reste privé. Chaque logiciel référencé conserve sa licence. DEYStudio est indépendant d’Adobe et des éditeurs des applications proposées.
