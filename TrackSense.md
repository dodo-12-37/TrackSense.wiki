## Liste des composants

Vous trouverez ci-dessous la liste exhaustive des composants nécessaires. Cependant, si vous voulez plus de détails sur chaque composant, vous pouvez les trouver [ici](https://github.com/dodo-12-37/TrackSense/tree/main/Composants).

- 1 Lilygo T-SIM7000G 16MB
- 1 Accéléromètre GY-87
- 1 Écran GC9A01
- 2 Boutons tactils TTP223B
- 1 Buzzer SFM-27
- 1 PCB TrackSense V1.0
- 2 Connecteurs femelle 2.54mm 16 pins
- 2 Connecteurs JST XH2.54 à angle droit femelle 4 pins
- 2 Connecteurs JST XH2.54 mâle 4 pins
- 2 Connecteurs JST XH2.54 à angle droit femelle 8 pins
- 2 Connecteurs JST XH2.54 mâle 8 pins
- 2 Résistances 10k&#x03A9;
- 80g de filament pour imprimante 3D
- 2 Rubans de velcro 20x200mm
- 1 Batterie 18650 3000mAh 3.7V
- 1 Carte microSD (max. 32go)
- 4 tiges filetées M2 50mm
- 6 Inserts filetés thermique M2 3mm
- 2 Vis M2 4mm
- 4 Écrous de verrouillage autobloquant M2

> ![Composants1](./Images/Composants/Composants_1.jpg)
> ![Composants2](./Images/Composants/Composants_2.jpg)
> ![Composants3](./Images/Composants/Composants_3.jpg)
> ![Composants4](./Images/Composants/Composants_4.jpg)

## Commande du PCB

Vous pouvez commander le PCB sur le site [**JLCPCB**](https://jlcpcb.com/). Pour ce faire, vous devez télécharger le fichier [Gerber V1.0 (.zip)](https://github.com/dodo-12-37/TrackSense/blob/main/Composants/PCB/V1.0/Gerber_PCB_TrackSense_Big_115.54X36mm_V1.0_ExportV1.1.zip) et le téléverser sur le site *JLCPCB*. Vous pouvez ensuite choisir les options suivantes: 

> ![Paramètres commande PCB sur JLCPCB](./Images/Manuel/Parametres_Commande_PCB_sur_JLCPCB.png)

Il faudra ensuite attendre quelques jours pour recevoir votre PCB. Il sera fabriqué et assemblé par JLCPCB en Chine.

## Soudure des composants

> ![Soudure acceleromètre](./Images/Soudure/Accelerometre.jpg)
> ![Soudure ecran](./Images/Soudure/Ecran.jpg)
> ![Soudure bouttons](./Images/Soudure/Bouttons.jpg)

## Impression de votre boitier

Télécharger les fichiers se trouvant dans le dossier [Boitier](https://github.com/dodo-12-37/TrackSense/tree/main/Composants/Boitier/V1.0) et les imprimer avec votre imprimante 3D.

> ![Impression recto](./Images/Impression/Ensemble_0.jpg)
> ![Impression verso](./Images/Impression/Ensemble_1.jpg)

## Assemblage

Lorsque vous aurez vos composants soudés et votre boitier imprimé, vous pouvez assembler votre TrackSense !

Pour réussir l'assemblage, veuillez suivre les instructions suivantes:

1. Mettre les inserts filets aux endroits prévus
    > ![Inserts](./Images/Photos_assemblage/Insert_Couvercle.jpg)
    > ![Inserts](./Images/Photos_assemblage/Insert_Boitier.jpg)

2. Visser les tiges filetées (garder suffisament de longueur)
    > ![Sangles](./Images/Photos_assemblage/Tiges.jpg)

3. Installer les boutons et l'écran dans le couvercle 
    > ATTENTION à l'emplacement des boutons 1 et 2 !
    > ![Couvercle](./Images/Photos_assemblage/Couvercle.jpg)

4. Positionner les sangles
    > ![Sangles](./Images/Photos_assemblage/Sangles.jpg)

5. Mettre l'antenne GPS
    > ![GPS](./Images/Photos_assemblage/Antenne_GPS.jpg)

6. Mettre l'antenne LTE
    > ![LTE](./Images/Photos_assemblage/Antenne_LTE.jpg)

7. Insérer le buzzer et le visser
    > ![Buzzer](./Images/Photos_assemblage/Buzzer.jpg)

8. Insérer le PCB dans les tiges filetées et brancher les connecteurs
    > ![PCB](./Images/Photos_assemblage/PCB_1.jpg)
    > ![PCB](./Images/Photos_assemblage/PCB_2.jpg)

9. Positionner le Lilygo et brancher les antennes (n'oubliez pas la batterie)
    > ![Lilygo](./Images/Photos_assemblage/Lilygo_0.jpg)
    > ![Lilygo](./Images/Photos_assemblage/Lilygo_1.jpg)
    > ![Lilygo](./Images/Photos_assemblage/Lilygo_2.jpg)

10. Fermer le boitier en laissant en faisant passer les tiges dans les trous prévus
    > ![Fermeture](./Images/Photos_assemblage/Fermeture_1.jpg)
    > ![Fermeture](./Images/Photos_assemblage/Fermeture_2.jpg)

11. Visser les écrous de fermeture
    > ![Écrous](./Images/Photos_assemblage/Ecrous.jpg)

12. Placer le bitognau sur le bouton d'alimentation
    > ![Bitoniau](./Images/Photos_assemblage/Bitoniau.jpg)

13. Positionner ensuite la carte microSD... Et voilà !
    > ![Bitoniau](./Images/Photos_assemblage/MicroSD.jpg)


## La suite !

Vous pouvez maintenant passer à l'installation de l'application embarquée dans votre TrackSense ! [Let's Go !](./Home#2-application-embarquée)
