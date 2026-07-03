import os
import asyncio
import logging
from telethon import TelegramClient, events
import sqlite3
from fastapi import FastAPI
import uvicorn
from contextlib import asynccontextmanager

logging.basicConfig(level=logging.INFO, format='%(asctime)s - %(levelname)s - %(message)s')

API_ID = int(os.getenv("API_ID", "123456"))
API_HASH = os.getenv("API_HASH", "your_api_hash")
BOT_TOKEN = os.getenv("BOT_TOKEN", "your_bot_token")
HEDEF_KANAL = os.getenv("HEDEF_KANAL", "kendi_kanaliniz")

# Takip edilecek indirim kanalları (Buraya istediğiniz kanalları ekleyin)
IND_KANALLARI = ['@indirim_kanali_1', '@indirim_kanali_2'] 

conn = sqlite3.connect('filtre.db', check_same_thread=False)
cursor = conn.cursor()
cursor.execute('''CREATE TABLE IF NOT EXISTS kurallar 
                  (keyword TEXT PRIMARY KEY, istisnalar TEXT)''')
conn.commit()

client = TelegramClient('bot_session', API_ID, API_HASH)

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Render başladığında Telegram botunu arka planda çalıştırır
    await client.start(bot_token=BOT_TOKEN)
    logging.info("Telegram Bot Başlatıldı!")
    yield
    await client.disconnect()

app = FastAPI(lifespan=lifespan)

@app.get("/")
def home():
    # UptimeRobot buraya istek atarak sistemi 7/24 uyanık tutacak
    return {"status": "alive", "message": "Bot Calisiyor ve Uyanik!"}

@client.on(events.NewMessage(pattern='/ekle (.+)'))
async def ekle(event):
    keyword = event.pattern_match.group(1).lower().strip()
    try:
        cursor.execute("INSERT INTO kurallar (keyword, istisnalar) VALUES (?, ?)", (keyword, ""))
        conn.commit()
        await event.reply(f"✅ **'{keyword}'** anahtar kelimesi listeye eklendi.")
    except sqlite3.IntegrityError:
        await event.reply("❌ Bu kelime zaten listenizde var.")

@client.on(events.NewMessage(pattern='/sil (.+)'))
async def sil(event):
    keyword = event.pattern_match.group(1).lower().strip()
    cursor.execute("DELETE FROM kurallar WHERE keyword = ?", (keyword,))
    if cursor.rowcount > 0:
        conn.commit()
        await event.reply(f"🗑️ **'{keyword}'** anahtar kelimesi silindi.")
    else:
        await event.reply("❌ Listede böyle bir kelime bulunamadı.")

@client.on(events.NewMessage(pattern='/istisna (.+)\\|(.+)'))
async def istisna_ekle(event):
    keyword = event.pattern_match.group(1).lower().strip()
    istisnalar = event.pattern_match.group(2).lower().strip()
    
    cursor.execute("UPDATE kurallar SET istisnalar = ? WHERE keyword = ?", (istisnalar, keyword))
    if cursor.rowcount > 0:
        conn.commit()
        await event.reply(f"✅ **'{keyword}'** kuralı için istisnalar güncellendi: `{istisnalar}`")
    else:
        await event.reply("❌ Önce bu kelimeyi `/ekle` komutu ile sisteme eklemelisiniz.")

@client.on(events.NewMessage(pattern='/listele'))
async def listele(event):
    cursor.execute("SELECT keyword, istisnalar FROM kurallar")
    kurallar = cursor.fetchall()
    if not kurallar:
        await event.reply("📭 Listeniz şu anda boş.")
        return
    
    mesaj = "📋 **Aktif Filtreleriniz:**\n\n"
    for kw, ist in kurallar:
        ist_yazi = f" (İstisnalar: {ist})" if ist else " (İstisna yok)"
        mesaj += f"• **{kw}**{ist_yazi}\n"
    await event.reply(mesaj)

@client.on(events.NewMessage(chats=IND_KANALLARI))
async def filtreleyici(event):
    if not event.message.text:
        return
    
    mesaj_metni = event.message.text.lower()
    cursor.execute("SELECT keyword, istisnalar FROM kurallar")
    kurallar = cursor.fetchall()
    
    for keyword, istisnalar in kurallar:
        if keyword in mesaj_metni:
            if istisnalar:
                istisna_listesi = [i.strip() for i in istisnalar.split(',') if i.strip()]
                if any(istisna in mesaj_metni for istisna in istisna_listesi):
                    continue 
            
            await client.send_message(HEDEF_KANAL, event.message)
            break

if __name__ == "__main__":
    port = int(os.getenv("PORT", "8000"))
    uvicorn.run(app, host="0.0.0.0", port=port)
