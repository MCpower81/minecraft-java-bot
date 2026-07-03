# 📖 Guide d'Utilisation du Bot Minecraft

## Démarrage Rapide

```bash
# 1. Cloner ou télécharger le projet
git clone https://github.com/MCpower81/minecraft-java-bot.git
cd minecraft-java-bot

# 2. Compiler
mvn clean package

# 3. Lancer
java -jar target/minecraft-java-bot-1.26.1.jar
```

## Configuration Serveur

### Serveur par Défaut
```
IP: YT_MC_power81.aternos.me
Port: 28772
```

### Changer le Serveur

Éditez `src/main/java/com/minecraft/bot/MinecraftBot.java`:

```java
// Ligne ~17-19
private static final String SERVER_IP = "votre-ip.com";
private static final int SERVER_PORT = 25565;
private static final String BOT_NAME = "VotreNom";
```

Puis recompiler:
```bash
mvn clean package
```

## Actions Personnalisées

### Ajouter des Messages de Chat

Dans `MinecraftBot.java`, méthode `performRandomAction()`, case 6:

```java
case 6:
    String[] messages = {
        "Votre message 1",
        "Votre message 2",
        "Votre message 3",
        // Ajoutez vos messages ici
    };
    botConnection.sendChat(messages[random.nextInt(messages.length)]);
    LOGGER.debug("💬 Action: Message chat");
    break;
```

### Modifier la Fréquence des Actions

Dans `MinecraftBot.java`, méthode `startRandomActions()`:

```java
// Actuellement: délai initial de 2s, puis toutes les 5s
actionTimer.scheduleAtFixedRate(new TimerTask() {
    @Override
    public void run() {
        if (botConnection != null && botConnection.isConnected()) {
            performRandomAction();
        }
    }
}, 2000, 5000); // Modifier ces valeurs (en millisecondes)
```

**Exemples:**
```java
// Agir toutes les 10 secondes
}, 5000, 10000);

// Agir toutes les secondes
}, 500, 1000);

// Agir toutes les 30 secondes
}, 15000, 30000);
```

### Modifier le Délai de Reconnexion

Dans `MinecraftBot.java`, ligne ~27:

```java
private static final long RECONNECT_DELAY = 3000; // 3000 = 3 secondes

// Exemples:
// 1000 = 1 seconde
// 5000 = 5 secondes
// 10000 = 10 secondes
```

### Modifier le Nombre de Tentatives de Reconnexion

Dans `MinecraftBot.java`, ligne ~26:

```java
private static final int MAX_RECONNECT_ATTEMPTS = 10; // Max 10 tentatives
```

## Exécution Avancée

### Garder le Bot en Arrière Plan (Linux/Mac)

```bash
nohup java -jar target/minecraft-java-bot-1.26.1.jar > bot.log &
```

Afficher les logs:
```bash
tail -f bot.log
```

Arrêter:
```bash
pkill -f minecraft-java-bot
```

### Lancer le Bot avec Plus de Mémoire

```bash
# Utiliser 2GB de RAM
java -Xmx2G -jar target/minecraft-java-bot-1.26.1.jar

# Utiliser 4GB de RAM
java -Xmx4G -jar target/minecraft-java-bot-1.26.1.jar
```

### Redémarrage Automatique (Linux)

Créer un script `start-bot.sh`:

```bash
#!/bin/bash

while true; do
    echo "Lancement du bot..."
    java -jar target/minecraft-java-bot-1.26.1.jar
    echo "Bot stoppé. Redémarrage dans 5 secondes..."
    sleep 5
done
```

Rendre exécutable:
```bash
chmod +x start-bot.sh

# Lancer
./start-bot.sh
```

## Dépannage

### Erreur: "Cannot find symbol"

```
[ERROR] ERROR in /path/to/MinecraftBot.java
[ERROR] cannot find symbol
```

**Solution:** Recompiler avec Maven:
```bash
mvn clean package -U
```

### Erreur: "Connection refused"

**Causes:**
- ❌ Serveur hors ligne
- ❌ Mauvaise IP ou port
- ❌ Pare-feu bloquant

**Vérifier la connexion:**
```bash
# Tester la connexion au serveur
ping YT_MC_power81.aternos.me

# Voir si le port est accessible (si nc installé)
nc -zv YT_MC_power81.aternos.me 28772
```

### Bot se déconnecte immédiatement

**Raisons possibles:**
1. Serveur demande Mojang Auth
2. Username déjà connecté
3. Serveur kicke les bots
4. Serveur whitelist

**Vérifier:**
```bash
# Lancer le bot et observer les logs
java -jar target/minecraft-java-bot-1.26.1.jar
```

Cherchez le message de kick:
```
🚫 Kick du serveur: [Raison du kick]
```

### Compilation échoue

```bash
# Nettoyer le cache Maven
mvn clean

# Forcer la mise à jour des dépendances
mvn -U clean package

# Vérifier la version de Java
java -version
```

Nécessite Java 11+

## Monitorer le Bot

### En Temps Réel

```bash
# Afficher les 50 dernières lignes de logs
tail -n 50 bot.log

# Suivre les logs en direct
tail -f bot.log

# Compter les messages de chat envoyés
grep -c "Message envoyé" bot.log

# Voir les reconnexions
grep "Reconnexion" bot.log
```

### Stats Globales

```bash
# Nombre de connexions réussies
grep -c "✓ CONNECTÉ" bot.log

# Nombre de déconnexions
grep -c "✗ DÉCONNECTÉ" bot.log

# Erreurs totales
grep -c "ERROR" bot.log
```

## Créer une Tâche Planifiée

### Windows (Planificateur de tâches)

1. Ouvrir Planificateur de tâches
2. Créer une tâche simple
3. Ajouter une action: Démarrer un programme
   ```
   java -jar C:\chemin\minecraft-java-bot-1.26.1.jar
   ```
4. Planifier (ex: Au démarrage)

### Linux (Cron)

```bash
# Éditer crontab
crontab -e

# Ajouter cette ligne pour lancer au démarrage:
@reboot cd /path/to/minecraft-java-bot && java -jar target/minecraft-java-bot-1.26.1.jar > bot.log 2>&1 &
```

### Linux (Systemd)

Créer `/etc/systemd/system/minecraft-bot.service`:

```ini
[Unit]
Description=Minecraft Java Bot
After=network.target

[Service]
Type=simple
User=your-user
WorkingDirectory=/path/to/minecraft-java-bot
ExecStart=/usr/bin/java -jar target/minecraft-java-bot-1.26.1.jar
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Activer:
```bash
sudo systemctl enable minecraft-bot
sudo systemctl start minecraft-bot

# Voir le statut
sudo systemctl status minecraft-bot

# Voir les logs
sudo journalctl -u minecraft-bot -f
```

## Astuces Utiles

✅ **Utilisez des chemins absolus** pour les scripts de lancement  
✅ **Testez sur un petit serveur** avant un serveur important  
✅ **Adaptez les messages** selon le contexte du serveur  
✅ **Surveillez les ressources** si 24/7  
✅ **Sauvegardez vos modifications** du code  
✅ **Vérifiez les règles du serveur** (pas d'auto-bot)  

---

Pour plus d'aide, consultez le [README principal](README.md)
