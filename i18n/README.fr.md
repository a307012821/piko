<p align="center">
  <a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.en.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <strong>Français</strong> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.vi.md">Tiếng Việt</a>
</p>

[![API Piko · Accéder au site officiel](../piko.svg)](https://pikoapi.com/?lang=fr)

<h1 align="center">API Piko</h1>

<p align="center">
  <strong>Une seule URL de base pour générer du texte, des images et des vidéos dans votre application.</strong><br>
  Vous pouvez aussi utiliser les modèles de Piko dans Codex CLI, Claude Code ou OpenCode.
</p>

<p align="center">
  <strong><a href="https://pikoapi.com/?lang=fr">Découvrir Piko ↗</a></strong> ·
  <a href="https://pikoapi.com/pricing?lang=fr">Modèles et tarifs</a> ·
  <a href="https://pikoapi.com/about">Documentation en chinois</a> ·
  <a href="https://pikoapi.com/dashboard">Tableau de bord</a>
</p>

Dans le [catalogue de Piko](https://pikoapi.com/pricing?lang=fr), filtrez les modèles par tâche ou par interface, comparez les tarifs et copiez un exemple de requête. Vous pouvez créer une clé API par environnement (développement, test, production), fixer un plafond et une date d’expiration pour chacune, puis suivre les requêtes dans le [tableau de bord](https://pikoapi.com/dashboard).

## Créer une fiche produit avec Piko

Un café lance un *cold brew à l’orange*. L’équipe vous envoie une photo et quelques arguments de vente. Pour présenter la boisson sur le site, il vous faut un texte d’accroche, une bannière et une vidéo de cinq secondes. Avec Piko, vous pouvez générer chaque élément séparément.

| Tâche | Exemple de consigne | Modèle et guide |
| --- | --- | --- |
| **Rédiger l’accroche** | « Café infusé à froid avec des zestes d’orange, sans sucre ajouté. Propose trois titres de six mots maximum, chacun évoquant une sensation différente en bouche. » | `gpt-6.2-sol-02`<br>[Générer du texte →](https://pikoapi.com/about#chat) |
| **Transformer la photo en bannière** | « Garde le verre et son étiquette. Place-le à droite sur une table en bois dans la lumière du matin. Laisse de la place à gauche pour le titre. » | `gpt-image-2.6-sunburst-02`<br>[Créer et retoucher des images →](https://pikoapi.com/about#images) |
| **Créer une vidéo de cinq secondes** | « La caméra remonte lentement le long du verre. Des gouttes glissent sur la paroi, un zeste d’orange tournoie entre les glaçons. Le plan se fige sur le bord du verre. » | `bd-seedance2.5`<br>[Créer et télécharger une vidéo →](https://pikoapi.com/about#videos) |

Pour changer le titre, il suffit de relancer le modèle de texte. La vidéo prend plus de temps à générer. Vous pouvez donc publier le texte et l’image, puis ajouter la vidéo dès qu’elle est prête.

**[Comparer les modèles et les tarifs →](https://pikoapi.com/pricing?lang=fr)** · [Voir les modèles les plus utilisés](https://pikoapi.com/rankings)

## Intégrer la génération d’images et de vidéos avec un assistant de programmation

Vous utilisez déjà un assistant pour coder ? Gardez votre modèle conversationnel et confiez les images et les vidéos à Piko. Pour retoucher une photo, par exemple, recherchez `gpt-image` dans le [catalogue](https://pikoapi.com/pricing?lang=fr), puis choisissez **Détails → API → Copier pour l’IA**. Vous obtenez les instructions d’appel du modèle, ses paramètres et des exemples.

[![Rechercher un modèle, ouvrir sa fiche, choisir l’onglet API et copier les instructions pour l’assistant](./model-guide.fr.gif)](https://pikoapi.com/pricing?lang=fr)

Collez ces instructions dans la conversation avec votre assistant et précisez la tâche. Vous pouvez reprendre cette consigne.

> Ajoute un bouton « Générer une bannière » à la fiche produit. Quand l’utilisateur envoie une photo, le serveur doit appeler l’API de retouche d’image. Conserve le verre et son étiquette et laisse de la place à gauche pour le titre. Prévois un seul aperçu. Indique-moi d’abord les paramètres nécessaires, le coût estimé et les fichiers que tu comptes modifier. Attends mon accord avant d’envoyer la requête.

[Guide d’intégration pour les agents](https://pikoapi.com/about#agent-tasks) · [Comprendre la facturation par tâche](https://pikoapi.com/about#billing)

## Utiliser Piko dans vos outils de développement

Pour que votre assistant utilise lui-même un modèle de Piko, [créez une clé API dédiée](https://pikoapi.com/about#keys), puis choisissez l’adresse et le protocole adaptés à votre outil. **Vérifiez le suffixe `/v1`**. Certains clients l’ajoutent automatiquement.

| Outil | URL de base | Protocole | Guide |
| --- | --- | --- | --- |
| Codex CLI | `https://pikoapi.com/v1` | Responses | [Configurer Codex](https://pikoapi.com/about#codex) |
| Claude Code | `https://pikoapi.com` | Anthropic Messages | [Configurer Claude Code](https://pikoapi.com/about#claude-code) |
| OpenCode | `https://pikoapi.com/v1` | Chat Completions | [Configurer OpenCode](https://pikoapi.com/about#opencode) |

### Changer de fournisseur avec CC Switch

Prenons l’exemple de Codex CLI. Notez le nom du fournisseur actif pour pouvoir revenir à votre configuration initiale.

1. Dans CC Switch, choisissez **Codex → Connexion directe → Ajouter un fournisseur → Tous → Configuration personnalisée**.
2. Saisissez `Piko Codex` comme nom et `https://pikoapi.com/v1` comme adresse. Désactivez « URL complète ». Dans le champ « API Key », collez uniquement la clé, sans préfixe.
3. Sélectionnez **Responses (natif)**. Parmi les modèles accessibles avec votre clé, choisissez un modèle de texte compatible avec Responses. Conservez son identifiant complet.
4. Enregistrez, activez Piko et vérifiez que le fournisseur est marqué comme actif. Rouvrez le terminal, démarrez une nouvelle session Codex et envoyez « Réponds uniquement OK, sans utiliser d’outils ».
5. Dans le [suivi de la consommation](https://pikoapi.com/dashboard), vérifiez l’heure et le modèle pour confirmer que la requête est passée par Piko. Ce test peut être facturé.

[Configurer CC Switch et rétablir le fournisseur précédent →](https://pikoapi.com/about#cc-switch)

## Envoyer une première requête depuis votre application

Cet exemple utilise Python et le SDK OpenAI pour proposer des titres autour du cold brew à l’orange. Si votre projet utilise déjà Chat Completions, comparez les valeurs de `base_url`, de la clé API et de l’identifiant du modèle avec celles de votre client.

<details>
<summary><strong>Exemple Python — afficher les modèles, puis choisir de générer ou non les titres</strong></summary>

Créez une clé dans la [gestion des clés API](https://pikoapi.com/keys) et installez le SDK avec `python -m pip install openai`. Le script lit la variable d’environnement locale `PIKO_API_KEY`. Si elle est absente, il vous demande la clé dans le terminal et masque la saisie. Ne copiez jamais votre clé dans le code source, le code exécuté par le navigateur ou une conversation.

```python
import os
from getpass import getpass
from openai import OpenAI

client = OpenAI(
    api_key=os.getenv("PIKO_API_KEY") or getpass("Clé API Piko : "),
    base_url="https://pikoapi.com/v1",
    max_retries=0,
)

# Cette requête liste les modèles accessibles sans générer de contenu.
available = {item.id for item in client.models.list().data}
print("Modèles disponibles", sorted(available))
model = "gpt-6.2-sol-02"
if model not in available:
    raise SystemExit("Affectez à la variable model l’identifiant d’un modèle de texte disponible qui prend en charge Chat Completions.")

if input("La génération consomme des crédits. Continuer ? [o/N] ").strip().lower() not in ("o", "y"):
    raise SystemExit

reply = client.chat.completions.create(
    model=model,
    messages=[{
        "role": "user",
        "content": "Propose trois titres de six mots maximum pour un café infusé à froid aux zestes d’orange, sans sucre ajouté.",
    }],
    max_completion_tokens=128,
    stream=False,
)
print(reply.choices[0].message.content)
```

Pour vérifier uniquement la clé, appuyez sur Entrée à la demande de confirmation.

</details>

<details>
<summary><strong>Aide-mémoire des appels API et des réponses</strong></summary>

Les chemins ci-dessous partent de `https://pikoapi.com`. Si l’URL de base de votre client contient déjà `/v1`, ne l’ajoutez pas une seconde fois.

| Usage | Méthode et chemin | Traitement |
| --- | --- | --- |
| Modèles disponibles | `GET /v1/models` | Lire les identifiants complets dans `data` |
| Conversation | `POST /v1/chat/completions` | Sans streaming, lire `choices[0].message.content` |
| Responses | `POST /v1/responses` | Extraire le texte du message dans `output` |
| Messages | `POST /v1/messages` | Lire les blocs de texte dans `content` |
| Création d’image | `POST /v1/images/generations` | Enregistrer l’image dans un format pris en charge |
| Retouche d’image | `POST /v1/images/edits` | Envoyer l’image de référence et les consignes |
| Création de vidéo | `POST /v1/videos` | Conserver l’identifiant de tâche renvoyé |
| Suivi de la vidéo | `GET /v1/videos/{id}` | Attendre le statut `completed` |
| Téléchargement | `GET /v1/videos/{id}/content` | Enregistrer la réponse dans un fichier vidéo |

Les protocoles et les paramètres varient selon le modèle. Consultez l’onglet **API** de sa fiche dans le [catalogue](https://pikoapi.com/pricing?lang=fr).

</details>

Vous utilisez un autre langage ? La documentation propose aussi des [commandes PowerShell et Bash pour lister les modèles](https://pikoapi.com/about#models) et des [exemples de génération de texte](https://pikoapi.com/about#chat).

## Comment estimer le coût d’une requête ?

- **Texte.** Les jetons d’entrée et de sortie sont facturés séparément. Pour comparer le coût du résumé d’un long document à celui d’une courte accroche, tenez compte des deux tarifs.
- **Images.** Seules les images générées avec succès sont comptabilisées. Testez d’abord la composition sur un aperçu avant de lancer une série.
- **Vidéos.** La facturation peut se faire à la vidéo, à la seconde ou au jeton. Pour comparer les tarifs d’un même clip de cinq secondes, choisissez une résolution et vérifiez si la durée d’une vidéo de référence entre dans le calcul.

Les modèles, les tarifs et les droits d’accès peuvent changer. Les noms et captures d’écran ci-dessus sont fournis à titre d’exemple. Vérifiez les tarifs de votre groupe dans le [catalogue](https://pikoapi.com/pricing?lang=fr) et les droits associés à votre clé avant de lancer une requête.

<details>
<summary><strong>Pourquoi ma clé ne donne-t-elle pas accès à un modèle du catalogue ?</strong></summary>

Le catalogue présente les modèles proposés sur la plateforme. Votre accès dépend du groupe et des restrictions de votre clé. [Listez les modèles disponibles](https://pikoapi.com/about#models), puis vérifiez les majuscules, le suffixe de version de l’identifiant et le protocole utilisé.

</details>

<details>
<summary><strong>Pourquoi une requête réussie n’apparaît-elle pas dans le tableau de bord ?</strong></summary>

Vérifiez le fournisseur actif et l’URL de base du client. Si vous utilisez CC Switch, fermez la session en cours, relancez l’outil et vérifiez si des variables d’environnement locales remplacent vos nouveaux réglages. Recherchez ensuite la requête par heure et par modèle dans le [suivi de la consommation](https://pikoapi.com/dashboard).

</details>

<details>
<summary><strong>La vidéo n’est pas prête. Faut-il renvoyer la requête ?</strong></summary>

Si vous avez reçu un identifiant de tâche, conservez-le et consultez son statut toutes les 5 à 10 secondes. Un nouvel envoi peut créer une autre tâche facturable. Lorsque la tâche est terminée, utilisez la même clé pour [télécharger la vidéo](https://pikoapi.com/about#videos).

</details>

---

<p align="center">
  <strong><a href="https://pikoapi.com/?lang=fr">Accéder à Piko →</a></strong> ·
  <a href="https://pikoapi.com/pricing?lang=fr">Choisir un modèle</a> ·
  <a href="https://pikoapi.com/about#quickstart">Démarrage rapide</a> ·
  <a href="https://pikoapi.com/about#faq">Questions fréquentes</a>
</p>

<p align="center">
  <a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.en.md">English</a> &nbsp;·&nbsp; <a href="./README.zh-TW.md">繁體中文</a> &nbsp;·&nbsp; <a href="./README.ja.md">日本語</a> &nbsp;·&nbsp; <strong>Français</strong> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.vi.md">Tiếng Việt</a>
</p>
