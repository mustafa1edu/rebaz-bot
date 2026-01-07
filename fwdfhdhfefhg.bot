import logging
from datetime import datetime, time
from telegram import Update, ChatPermissions
from telegram.ext import Application, CommandHandler, MessageHandler, ChatMemberHandler, filters, ContextTypes

# ڕێکخستنی تۆکن و ناوی بۆت
TOKEN = "8544992144:AAG2fBwQBc7cyHOU6u7gkbzlODA3LtC-qaU"
BOT_USERNAME = "@fwdfhdhfefhgbot"

# ڕێکخستنی لۆگینگ
logging.basicConfig(
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    level=logging.INFO
)

# کاتی خامۆشی (شەو ١٢ بۆ بەیانی ٧)
SILENT_START = time(0, 0)  # 12:00 شەو
SILENT_END = time(7, 0)    # 7:00 بەیانی

# بایۆی بۆت
BOT_BIO = "🤖 بۆتی چات - لە کاتی خامۆشیدا چات ڕێگە پێنادرێت | لینک نەنێرە بەڕاستەوخۆ باند دەبیت"

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """فەرمانی /start"""
    user = update.effective_user
    await update.message.reply_text(
        f"سڵاو {user.first_name}!\nمن بۆتی چاتم بۆ ئەم گروپە. تکایە ڕێنماییەکان بخوێنەوە."
    )

async def welcome_new_member(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """پێشوازی لە ئەندامە نوێیەکان"""
    for member in update.chat_member.new_chat_members:
        if member.id == context.bot.id:
            # کاتێک بۆت دەخرێتە ناو گروپەوە
            await context.bot.send_message(
                chat_id=update.effective_chat.id,
                text="سڵاو! من بۆتی چاتم بۆ ئەم گروپە. تکایە بایۆکەم بخوێنەوە."
            )
            # دانانی بایۆ
            try:
                await context.bot.set_my_short_description(short_description=BOT_BIO)
            except Exception as e:
                logging.error(f"نەتوانرا بایۆ دابنرێت: {e}")
        else:
            # پێشوازی لە ئەندامانی نوێ
            welcome_text = f"بەخێربێیت بۆ گروپەکە {member.first_name}! 👋\nتکایە ڕێنماییەکان بەوردەیی بخوێنەوە."
            await context.bot.send_message(
                chat_id=update.effective_chat.id,
                text=welcome_text
            )

async def silent_mode_check(context: ContextTypes.DEFAULT_TYPE):
    """پشکنینی دۆخی خامۆشی و دانانی چات بۆ کۆڵ"""
    chat_id = context.job.chat_id
    now = datetime.now().time()
    
    # پشکنین ئایا لە کاتی خامۆشیداین
    if SILENT_START <= now <= SILENT_END:
        permissions = ChatPermissions(
            can_send_messages=False,
            can_send_media_messages=False,
            can_send_polls=False,
            can_send_other_messages=False,
            can_add_web_page_previews=False,
            can_change_info=False,
            can_invite_users=False,
            can_pin_messages=False
        )
        try:
            await context.bot.set_chat_permissions(chat_id=chat_id, permissions=permissions)
            await context.bot.send_message(
                chat_id=chat_id,
                text="🔕 دۆخی خامۆشی چالاکە! چات کردن قەدەغەکراوە تا کاتژمێر ٧ی بەیانی."
            )
        except Exception as e:
            logging.error(f"نەتوانرا دۆخی خامۆشی جێبەجێ بکرێت: {e}")
    else:
        permissions = ChatPermissions(
            can_send_messages=True,
            can_send_media_messages=True,
            can_send_polls=True,
            can_send_other_messages=True,
            can_add_web_page_previews=True,
            can_change_info=False,
            can_invite_users=True,
            can_pin_messages=False
        )
        try:
            await context.bot.set_chat_permissions(chat_id=chat_id, permissions=permissions)
        except Exception as e:
            logging.error(f"نەتوانرا دۆخی خامۆشی لاببرێت: {e}")

async def handle_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """بەڕێوەبردنی نامەکانی چات"""
    message = update.message
    user = update.effective_user
    
    # پشکنین بۆ لینک
    if message.text and ('http://' in message.text or 'https://' in message.text or 't.me' in message.text):
        try:
            # سڕینەوەی نامەکە
            await message.delete()
            
            # باندکردنی بەکارهێنەر
            await context.bot.ban_chat_member(
                chat_id=message.chat_id,
                user_id=user.id
            )
            
            # نامەی ڕاگەیان
            warning = f"🚫 بەکارهێنەر {user.first_name} بەهۆی ناردنی لینکەوە باند کرا!"
            await context.bot.send_message(
                chat_id=message.chat_id,
                text=warning
            )
        except Exception as e:
            logging.error(f"نەتوانرا لینک بەڕێوەببرێت: {e}")

async def error_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """هەڵە ڕاگەیاندن"""
    logging.error(f"هەڵە: {context.error}")
    if update and update.effective_message:
        await update.effective_message.reply_text(
            "هەڵەیەک ڕوویدا! تکایە دووبارە هەوڵ بدەوە."
        )

def main():
    """بەڕێوەبردنی سەرەکی"""
    # دروستکردنی ئەپلیکەیشن
    app = Application.builder().token(TOKEN).build()
    
    # دانانی فەرمانەکان
    app.add_handler(CommandHandler("start", start))
    app.add_handler(ChatMemberHandler(welcome_new_member, ChatMemberHandler.CHAT_MEMBER))
    
    # دانانی بەڕێوەبەری نامە
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_message))
    
    # دانانی بەڕێوەبەری هەڵە
    app.add_error_handler(error_handler)
    
    # دەستپێکردنی بۆت
    logging.info(f"بۆت دەستی پێکرد... {BOT_USERNAME}")
    app.run_polling(allowed_updates=Update.ALL_TYPES)

if __name__ == '__main__':
    main()