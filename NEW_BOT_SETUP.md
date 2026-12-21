# New bot (replaces bot 3 + bot 4)

Same code as bot 3, plus: it opens OLD bot 3 and bot 4 links (normal + ab_ auto-batch).

Railway variables = copy bot 3's variables, then change/add:
- TG_BOT_TOKEN        new bot token
- CHANNEL_ID          new database channel id
- DATABASE_NAME       a new name, e.g. NewBot
- AUTO_BATCH_ENABLED  True
- OLD_DB_CHANNELS     "<bot 3 database id> <bot 4 database id>"
- OLD_MONGO_1_URL / OLD_MONGO_1_NAME   bot 3's DATABASE_URL / DATABASE_NAME
- OLD_MONGO_2_URL / OLD_MONGO_2_NAME   bot 4's DATABASE_URL / DATABASE_NAME
