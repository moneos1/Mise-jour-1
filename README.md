# Mise-jour-1
# Moneos Network — Site  Site vitrine de Moneos Network (DeFi sur BSC : staking, smart contracts, dashboard Web3, parrainage, DAO).  - **Prod :** https://moneos-site.vercel.app - **Code principal :** ce dépôt - **Contact :** contact@moneos.network  ## Déploiement  ### Vercel (recommandé) - Framework : **Other** -  
# Moneos Network — Site

Site vitrine de Moneos Network (DeFi sur BSC : staking, smart contracts, dashboard Web3, parrainage, DAO).

- **Prod :** https://moneos-site.vercel.app
- **Code principal :** ce dépôt
- **Contact :** contact@moneos.network

## Déploiement

### Vercel (recommandé)
- Framework : **Other**
- Build command : *(vide)*
- Output directory : `/`
- Chaque **push sur `main`** redéploie automatiquement.

### GitHub Pages (option)
- Settings → Pages → **Deploy from a branch** → `main` / `/ (root)`
- Fichier optionnel : `.nojekyll`

## Ajouter l’assistant AI (chat)
Ajoutez le snippet du widget (ex. Botpress) juste avant `</body>` dans `index.html` :
```html
<script src="https://cdn.botpress.cloud/webchat/v1/inject.js"
  botId="VOTRE_BOT_ID"
  messagingUrl="https://messaging.botpress.cloud"
  clientId="VOTRE_CLIENT_ID">
</script>
