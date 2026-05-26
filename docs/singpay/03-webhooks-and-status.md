# Suivi et Validation du Paiement SingPay

Une fois le paiement Push USSD déclenché sur le téléphone du client, l'action est asynchrone : le client peut prendre 30 secondes pour taper son code PIN, ou il peut annuler.

Il faut donc que wacrm soit capable de **savoir quand le paiement est réellement terminé** pour déclencher la suite du Flow (ex: envoyer la facture PDF sur WhatsApp).

## Approche 1 : Webhook SingPay (Recommandé)

Si l'API SingPay permet de configurer une URL de Webhook dans votre Dashboard marchand (ou via l'API lors de la demande de paiement), c'est la méthode la plus propre.

1. **Création d'une route API Webhook dans wacrm :**
   Fichier : `src/app/api/singpay/webhook/route.ts`

```typescript
import { NextResponse } from "next/server";
import { supabaseAdmin } from "@/lib/supabase/admin"; // Le service-role key

export async function POST(request: Request) {
  try {
    const data = await request.json();
    
    // 1. Vérifier la signature/l'origine de SingPay pour la sécurité
    
    const { reference, status, amount } = data;

    if (status === "SUCCESS") {
      // 2. Mettre à jour la base de données (ex: changer le statut du Deal dans wacrm)
      // await supabaseAdmin.from('deals').update({ status: 'won' }).eq('reference', reference);

      // 3. Déclencher un message WhatsApp de confirmation au client
      // WhatsAppService.sendMessage(contactId, "Merci, paiement reçu avec succès !");
    }

    return NextResponse.json({ received: true });
  } catch (err) {
    return NextResponse.json({ error: "Webhook Error" }, { status: 500 });
  }
}
```

## Approche 2 : Polling du statut de la transaction (Automations)

Si les webhooks ne sont pas disponibles, wacrm devra vérifier le statut manuellement grâce à la fonction `singpay.checkTransactionStatus()`.

Ceci peut s'intégrer grâce à une étape "Wait" (Attendre) dans le moteur d'automatisation de wacrm :

1. L'action `executeSingpayPayment` est déclenchée. Elle retourne l'ID de transaction (ex: `TXN_12345`).
2. Le Flow de wacrm entre dans un état de **"Attente de paiement"**.
3. Une tâche planifiée (CRON, gérée nativement par le système d'automation de wacrm) vérifie toutes les minutes :
   
```typescript
import { singpay } from "@/lib/singpay";

async function verifyPendingPayments() {
  const pendingTransactions = ["TXN_12345", "TXN_67890"]; // Récupéré depuis la DB

  for (const txnId of pendingTransactions) {
    const statusInfo = await singpay.checkTransactionStatus(txnId);
    
    if (statusInfo.status === "SUCCESS") {
      // Reprendre le Flow WhatsApp : Envoyer le reçu
    } else if (statusInfo.status === "FAILED") {
      // Reprendre le Flow WhatsApp : Message d'échec "Paiement annulé"
    }
  }
}
```

## Génération de Liens Web (Alternative)

Si un client étranger ou n'ayant pas Airtel/Moov souhaite payer, le bot WhatsApp peut aussi générer un lien Web. Au lieu d'utiliser le push USSD, on utilise la méthode `generatePaymentLink`.

Le bot enverra simplement le lien généré dans la conversation WhatsApp :

```typescript
const linkInfo = await singpay.generatePaymentLink(
  1500, 
  'REF-WEB-001', 
  'https://votrecrm.com/payment/success', 
  'https://votrecrm.com/payment/failed'
);

// Envoi du message WhatsApp :
// "Veuillez cliquer sur ce lien sécurisé pour payer par carte bancaire : " + linkInfo.link
```
