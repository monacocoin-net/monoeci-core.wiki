

_[English version here](https://github.com/monoeci-project/monoeci-core/new/master/monoeci-docs/Frequently-Asked-Questions-(FAQ))_

## Tout d'abord assurer vous de regardez le status de votre masternode sur tool.monoeci.io ( le status que donne le wallet peut-être faux ) 

## 1. Quand vous entrez “ monoeci-cli masternode status ” ( sur votre serveur ) vous avez :

  ### "Not capable masternode: Masternode not in masternode list"

Regardez votre fichier de configuration de masternode ( au sein de votre wallet ) 
Vous devriez avoir une ligne comme celle-ci : 
alias(le nom que porte l'adresse ayant reçus les 1000 XMCC ) @IP( de votre serveur):24157 l'adresse générée via "masternode genkey" le hash de la transaction de votre transaction ( collateral ) + l'index 
Si non mettez là , si vous l'avez déja , redémarrez votre wallet et relancer votre masternode via l'onglet masternode ou via la commande : " start-alias "

  ### "Not capable masternode: Invalid protocol version"

Regardez si vous avez bien des versions identiques entre votre wallet et votre masternode .
Mettez à jour votre wallet ou votre masternode pour qu'elles aient les même versions et ainsi utilisent les mêmes protocoles . 

## 2. Quand vous regardez le status de votre masternode ( sur tool.monoeci.io ) vous avez : 

  ### WATCHDOG_EXPIRED 

C'est un problème du à une mauvaise installation de la sentinel ( dans 95% des cas ) 

Regardez votre crontab : 

`su user`
`crontab -e` ( select nano )

and regardez si vous avez bien cette ligne : 

`* * * * * cd /home/your user/sentinel && ./venv/bin/python bin/sentinel.py >/dev/null 2>&1`

Si vous ne l'avez pas , mettez là 

Si vous l'avez déjà , entrer ça : 

`su user `

`cd sentinel && ./venv/bin/py.test ./test `

Si le test passe sans aucune erreur , relancez votre masternode de puis votre wallet ;)

  ### NEW_START_REQUIRED 

Vous avez juste à relancez votre masternode depuis votre wallet : 
Depuis la console de débogage avec la commande start-alias 
Ou depuis l'onglet masternode ( à faire afficher depuis les réglages ) 

  ### PRE_ENABLED

Ceci est un status temporaire , il dure entre 5 et 10 minutes environs ( max 60 )

## 3. Si vous trouvez le temps de téléchargement de la blockchain ( des blocks ) est trop long : 
[ ou simplement que vous remarquez que vous n’êtes pas connecté à plusieurs noeuds => en bas à droite de votre wallet ]

Allez sur : https://www.coinexchange.io/network/peers/XMCC
Masternode ( wallet du serveur ) : 
Copié & collé environ 15 @Ip ( + les addnodes ) et placez les dans le fichier monoeci.conf ( avec nano )
Wallet : 
Copié & collé les 15 @Ip ( + les addnodes ) et placez les dans le fichier monoeci.conf <=> fichier de configuration du portefeuille et re-démarrer votre wallet ,
ou ajoutez les manuellement une à une depuis la console de débogage avec la commande : 
`addnode @IP add` 

## 4. Si vous avez un problème non résolus , venez nous envoyez votre problème sur notre discord : 
https://discord.gg/Y8WDZAy

Si vous avez des suggestions aussi ;) 












