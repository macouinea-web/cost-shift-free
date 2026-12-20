# 25 % ou 33,33 % pour le même article ?

Vous achetez à **30 CHF** et vendez à **40 CHF**. Les 10 CHF de marge représentent **25 % du prix de vente** (taux de marque) ou **33,33 % du coût d’achat** (taux de marge, arrondi). Dans Cost Shift, la colonne **Margin** utilise le prix de vente.

## Refaites le calcul gratuitement

1. Sur ordinateur, [téléchargez Cost Shift Free](https://github.com/macouinea-web/cost-shift-free/releases/download/demo-2026-12-20/Cost-Shift-Free.zip). Décompressez le ZIP et ouvrez `Cost Shift Free.html` dans votre navigateur.
2. Enregistrez les deux exemples fictifs [Boutique-CHF.csv](Boutique-CHF.csv) et [Fournisseur-CHF.csv](Fournisseur-CHF.csv) avec le bouton **Download raw file** de chaque page GitHub.
3. Cliquez sur **Compare CSV files**. Chargez Boutique dans **Store** et Fournisseur dans **Supplier**. Gardez la cible à **30 %** et vérifiez les correspondances avant de lancer le calcul.

| Fichier | Champs dans l’ordre | Colonnes à choisir |
|---|---|---|
| Store | Store SKU, Selling price, Previous cost | SKU, Retail, Average |
| Store | Units sold, Other / unit | Sales, Freight |
| Supplier | Supplier SKU, New cost | Part, Wholesale |

## Un centime peut changer la décision

| Référence | Vente HT | Nouveau coût | Margin | Prix minimum pour 30 % |
|---|---:|---:|---:|---:|
| VENTE | 40,00 | 30,00 | 25,00 % | 42,86 |
| SEUIL-1 | 45,71 | 32,00 | 29,99 % | 45,72 |
| SEUIL-2 | 45,72 | 32,00 | 30,01 % | 45,72 |

À 32 CHF de coût, divisez 32 par 0,70. Le résultat dépasse 45,71. Il faut arrondir **au centime supérieur** pour tenir la cible. Les montants sont en CHF hors taxes, sans frais supplémentaires. Ajoutez vos frais unitaires avant de décider d’un prix réel.

**Jusqu’à 25 lignes par fichier**, gardez la version gratuite. Pour traiter un catalogue plus grand, [Cost Shift complet coûte 39 USD en achat unique](https://macouinea.gumroad.com/l/cost-shift?utm_source=github&utm_medium=suisse&utm_campaign=marge25). Interface en anglais, licence pour une entreprise, deux CSV UTF-8 de 50 000 lignes et 15 Mo maximum chacun.

[Retour au rapport et aux exemples FR / DE](Suisse.md)
