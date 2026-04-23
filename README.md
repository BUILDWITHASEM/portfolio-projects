# portfolio-projects
# Portfolio — Projets sélectionnés

Ce repo référence mes principaux projets en cours et en production.
Le code source de certains projets reste privé (clients, propriété intellectuelle),
mais je peux partager l'architecture, les décisions techniques et des démos sur demande.

---

## 🎟️ BOUNCE — Plateforme de billetterie événementielle

**Statut** : En production · Publié sur l'App Store · Revenus réels

Application native iOS de billetterie live, développée en solo de la conception à la soumission App Store.

### Fonctionnalités clés
- Gestion d'événements, ventes de billets, scanner dédié
- Intégration d'API externes (Shotgun, Dice) avec logique de redirection
- Système automatisé de génération de contenu SEO
- Back-office et tableau de bord organisateur

### Stack
`Node.js` · `Express` · `MySQL` · `Vanilla JS` · `Capacitor` · `App Store Connect` · `Scaleway VPS`

### Défis techniques
- Synchronisation temps réel entre le scanner iOS et le backend
- Intégration du processus de publication App Store (certificats, profils, TestFlight)
- Gestion de la scalabilité serveur sous pics de trafic (ouverture de billetterie)

---

## 🤖 ISAAC — Agent IA autonome personnel

**Statut** : En production · Usage personnel quotidien

Agent conversationnel multi-modèles déployé sur VPS Scaleway, accessible via Telegram.

### Architecture
```
User (Telegram)
      ↓
   Router intelligent (classifier local)
   ├─→ Tâche simple     → Qwen 7B local
   ├─→ Tâche complexe   → Claude API (primaire)
   └─→ Fallback         → DeepSeek / Haiku
      ↓
   Serveur MCP unifié (asem-tools)
   ├─→ IONOS Webmail (IMAP/SMTP)
   ├─→ Google Calendar
   └─→ WhatsApp
```

### Stack
`Node.js` · `Claude API` · `MCP (Model Context Protocol)` · `WebSocket` · `Scaleway VPS` · `PM2` · `Nginx`

### Points d'intérêt
- Routing intelligent entre modèles locaux et API pour optimiser coût/latence
- Serveur MCP custom partagé entre plusieurs agents
- Mémoire conversationnelle persistante

---

## 🏛️ ArchAI — SaaS IA pour l'architecture

**Statut** : En développement actif · Beta avec écoles partenaires

Application web pour étudiants et professionnels en architecture : génération de rendus photoréalistes à partir de choix cliquables guidés.

### Pipeline
1. L'utilisateur sélectionne style, matériaux, ambiance via interface guidée
2. Claude Haiku construit et optimise le prompt de génération
3. Gemini (Nano Banana) génère l'image photoréaliste
4. L'utilisateur itère ou exporte

### Stack
`Node.js` · `Claude API` · `Gemini API` · `MySQL` · `Vanilla JS`

### Modèle économique
- B2C : abonnement mensuel étudiant
- B2B : licence annuelle école

---

## 📊 asem-prospect — Prospection B2B augmentée par IA

**Statut** : En cours · Produit commercialisable

Système de génération de leads B2B exploitant les données Pappers (entreprises françaises).

### Composants
- **Extraction Pappers** : requêtes ciblées par secteur, taille, géographie
- **Vérificateur SMTP custom** : validation d'emails en temps réel
- **Fallback Hunter.io** : quand la vérification SMTP échoue
- **Couche d'enrichissement IA** : qualification automatique par Claude

### Stack
`Node.js` · `Pappers API` · `SMTP` · `Hunter.io` · `Claude API`

### Différenciateur
Outils équivalents sur le marché : 200€/mois. asem-prospect vise 30-50€/mois
avec qualification IA en sortie (segmentation automatique, scoring).

---

## 🤝 Agent IA hôtelier « Emma » — Démonstrateur WhatsApp

**Statut** : Produit de formation · Utilisé en live

Agent conversationnel WhatsApp complet pour un hôtel fictif, utilisé comme démo lors
des formations destinées aux dirigeants de TPE/PME.

### Stack
`Twilio` · `Groq (Llama 3.3 70B)` · `n8n` · `Docker` · `Node.js`

### Objectif pédagogique
Montrer en live qu'un agent IA connecté à un outil métier (WhatsApp) peut gérer
80% des interactions clients d'un hôtel : réservations, questions courantes,
horaires, services — en 2 semaines de dev.

---

## Me contacter

- 🌐 **Portfolio** : [buildwithasem.com](https://buildwithasem.com)
- 💼 **LinkedIn** : [yacer-zozi](https://linkedin.com/in/yacer-zozi)
- 📧 **Email** : yacerpro@hotmail.com

Ouvert aux missions freelance (dev, IA, automatisation, formation) et aux échanges techniques.
