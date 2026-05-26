# Intégration de SingPay dans les Automatisations (Flows)

L'objectif est de permettre au créateur du bot WhatsApp dans `wacrm` de pouvoir ajouter une action **"Demander un paiement Mobile"** directement dans l'interface visuelle des Flows.

## 1. Comment ça va fonctionner côté client WhatsApp

1. Le client envoie un message : *"Je veux payer ma commande"*.
2. Le Flow de wacrm est déclenché.
3. Le Flow exécute une action personnalisée **SingPay** en arrière-plan.
4. L'action récupère le numéro de téléphone du client (`contact.phone`), vérifie l'opérateur (Airtel ou Moov), et déclenche un paiement Push USSD via `singpay.payAirtel()` ou `singpay.payMoov()`.
5. Le client reçoit un Pop-up USSD sur son téléphone : *"Approuvez le paiement de 5000 FCFA"*.

## 2. Le code d'exécution de l'Action

Dans le moteur d'exécution des automatisations de wacrm (probablement situé dans `src/lib/automations` ou `src/app/api/webhooks/whatsapp`), nous pourrons créer une fonction d'action spécifique :

```typescript
import { singpay } from "@/lib/singpay";
import { parsePhoneNumber } from "libphonenumber-js"; // Pour nettoyer le format du numéro

export async function executeSingpayPayment(
  contactPhone: string, 
  amount: number, 
  reference: string
) {
  try {
    // 1. Nettoyer le numéro pour le format local Gabon (sans +241 par ex)
    const localPhone = formatToGabonLocal(contactPhone); 
    
    // 2. Détecter l'opérateur (07 = Airtel, 06 = Moov)
    const operator = detectOperator(localPhone);

    let result;
    if (operator === "AIRTEL") {
       result = await singpay.payAirtel(amount, localPhone, reference);
    } else if (operator === "MOOV") {
       result = await singpay.payMoov(amount, localPhone, reference);
    } else {
       throw new Error("Opérateur non supporté pour le push USSD");
    }

    return { success: true, data: result };

  } catch (error) {
    console.error("Erreur de paiement SingPay:", error);
    return { success: false, error: error.message };
  }
}

// Utilitaires de détection
function formatToGabonLocal(phone: string) {
  // Convertit +24177123456 -> 077123456
  // À implémenter selon le format stocké en DB
}

function detectOperator(localPhone: string) {
  if (localPhone.startsWith("07")) return "AIRTEL";
  if (localPhone.startsWith("06")) return "MOOV";
  return "UNKNOWN";
}
```

## 3. Intégration Visuelle (Frontend)

Dans l'interface de création de Flow (`src/components/flows/flow-builder.tsx`), il faudra rajouter un nouveau type de nœud (Node) : `payment_singpay`.

Ce nœud demandera 2 paramètres au marchand :
- Le montant (ex: 5000)
- La référence de la commande (ex: "Commande #123")

Lorsque le flux arrivera à ce nœud, le backend exécutera la fonction `executeSingpayPayment` ci-dessus.
