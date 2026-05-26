# Configuration de SingPay SDK dans wacrm

Cette documentation explique comment préparer l'environnement de `wacrm` pour utiliser le module de paiement mobile Gabonais **SingPay** via le package `singpay-sdk`.

## 1. Installation du package

Exécutez la commande suivante à la racine du projet pour installer le SDK :

```bash
npm install singpay-sdk
```

## 2. Variables d'environnement

Vous devez ajouter les identifiants de votre compte marchand SingPay dans le fichier `.env.local` de wacrm.

Ajoutez les lignes suivantes dans votre `.env.local` :

```env
# ============================================================
# SINGPAY (Paiement Mobile Gabon)
# ============================================================
SINGPAY_CLIENT_ID=votre_client_id
SINGPAY_CLIENT_SECRET=votre_client_secret
SINGPAY_WALLET=votre_wallet_id
# Mettre à "true" en production, "false" en développement
SINGPAY_IS_PRODUCTION=false
```

## 3. Création du client SingPay (Singleton)

Pour éviter d'instancier le SDK à chaque requête, créez un fichier `src/lib/singpay.ts` qui exportera l'instance prête à l'emploi.

**Création du fichier `src/lib/singpay.ts` :**

```typescript
import SingPay from "singpay-sdk";

if (!process.env.SINGPAY_CLIENT_ID || !process.env.SINGPAY_CLIENT_SECRET || !process.env.SINGPAY_WALLET) {
  console.warn("⚠️ Les variables d'environnement SingPay sont manquantes.");
}

export const singpay = new SingPay({
  clientId: process.env.SINGPAY_CLIENT_ID || "",
  clientSecret: process.env.SINGPAY_CLIENT_SECRET || "",
  walletId: process.env.SINGPAY_WALLET || "",
  isProduction: process.env.SINGPAY_IS_PRODUCTION === "true",
});
```

Cette instance `singpay` pourra désormais être importée n'importe où dans le code backend de wacrm (Webhooks, API routes, Automation Engine) pour déclencher des paiements.
