# AM-BROTHERS-BOT
Telegram shop bot for AM BROTHERS — Free Fire diamonds, vouchers and level services.

import os
import json
import uuid
from flask import Flask, request
import telebot
from telebot import types

TOKEN = os.getenv("BOT_TOKEN")
ADMIN_ID = 8903056315
CARD_INFO = os.getenv("ALIF_PAYMENT_DETAILS", "Маълумоти пардохтро админ ворид мекунад")
WEBHOOK_SECRET = os.getenv("WEBHOOK_SECRET", "AMbrothersSecret2026")

if not TOKEN:
    raise RuntimeError("BOT_TOKEN is not configured")

bot = telebot.TeleBot(TOKEN)
app = Flask(__name__)

products = {
    "100 💎": 9,
    "300 💎": 25,
    "Ваучер Lite": 5,
    "Ваучер Weekly": 16,
    "Ваучер Monthly": 65,
    "LVL 5": 6,
    "LVL 10": 9,
    "LVL 15": 9,
    "LVL 20": 9,
    "LVL 25": 9,
    "LVL 30": 10
}

users = {}
orders = {}

def save_orders():
    with open("orders.json", "w", encoding="utf-8") as f:
        json.dump(orders, f, ensure_ascii=False, indent=2)

def load_orders():
    global orders
    try:
        with open("orders.json", "r", encoding="utf-8") as f:
            orders = json.load(f)
    except (FileNotFoundError, json.JSONDecodeError):
        orders = {}

load_orders()

def main_menu():
    kb = types.ReplyKeyboardMarkup(resize_keyboard=True)
    kb.row("💎 Алмосҳо", "🎟 Ваучерҳо")
    kb.row("🏆 LVL", "📦 Фармоишҳои ман")
    kb.row("☎️ Тамос")
    return kb

def product_menu(items):
    kb = types.InlineKeyboardMarkup()
    for name in items:
        price = products[name]
        kb.add(types.InlineKeyboardButton(
            f"{name} — {price} сомонӣ",
            callback_data="buy:" + name
        ))
    return kb

@bot.message_handler(commands=["start"])
def start(message):
    users[message.from_user.id] = {"step": None}
    bot.send_message(
        message.chat.id,
        "👋 Хуш омадед ба AM BROTHERS!\n\n"
        "💎 Мағозаи Free Fire\n"
        "Маҳсулоти дилхоҳатонро интихоб кунед.",
        reply_markup=main_menu()
    )

@bot.message_handler(func=lambda m: m.text == "💎 Алмосҳо")
def diamonds(message):
    bot.send_message(
        message.chat.id,
        "💎 Алмосҳои Free Fire:",
        reply_markup=product_menu(["100 💎", "300 💎"])
    )

@bot.message_handler(func=lambda m: m.text == "🎟 Ваучерҳо")
def vouchers(message):
    bot.send_message(
        message.chat.id,
        "🎟 Ваучерҳоро интихоб кунед:",
        reply_markup=product_menu([
            "Ваучер Lite",
            "Ваучер Weekly",
            "Ваучер Monthly"
        ])
    )

@bot.message_handler(func=lambda m: m.text == "🏆 LVL")
def levels(message):
    bot.send_message(
        message.chat.id,
        "🏆 Сатҳи дилхоҳро интихоб кунед:",
        reply_markup=product_menu([
            "LVL 5", "LVL 10", "LVL 15",
            "LVL 20", "LVL 25", "LVL 30"
        ])
    )

@bot.callback_query_handler(func=lambda c: c.data.startswith("buy:"))
def choose_product(call):
    name = call.data[4:]
    if name not in products:
        bot.answer_callback_query(call.id, "Маҳсулот ёфт нашуд")
        return

    users[call.from_user.id] = {
        "step": "game_id",
        "product": name,
        "price": products[name]
    }

    bot.answer_callback_query(call.id)
    bot.send_message(
        call.message.chat.id,
        f"Шумо интихоб кардед: {name}\n"
        f"Нарх: {products[name]} сомонӣ\n\n"
        "Акнун Game ID ва nickname-и Free Fire-ро фиристед."
    )

@bot.message_handler(func=lambda m: users.get(m.from_user.id, {}).get("step") == "game_id")
def get_game_id(message):
    user = users[message.from_user.id]
    order_id = str(uuid.uuid4())[:8]

    order = {
        "id": order_id,
        "user_id": message.from_user.id,
        "name": message.from_user.first_name,
        "username": message.from_user.username or "",
        "product": user["product"],
        "price": user["price"],
        "game_id": message.text,
        "status": "waiting_payment"
    }

    orders[order_id] = order
    user["order_id"] = order_id
    user["step"] = "receipt"
    save_orders()

    bot.send_message(
        message.chat.id,
        f"📦 Фармоиш: {order_id}\n"
        f"Маҳсулот: {order['product']}\n"
        f"Маблағ: {order['price']} сомонӣ\n\n"
        f"💳 Пардохт бо ALIF:\n{CARD_INFO}\n\n"
        "Пас аз пардохт расидро ҳамчун акс фиристед.\n"
        "Фармоиш баъди санҷиши админ тасдиқ мешавад."
    )

@bot.message_handler(content_types=["photo"])
def get_receipt(message):
    user = users.get(message.from_user.id, {})
    if user.get("step") != "receipt":
        bot.reply_to(message, "Аввал маҳсулотро интихоб кунед: /start")
        return

    order_id = user["order_id"]
    order = orders.get(order_id)

    if not order:
        bot.reply_to(message, "Фармоиш ёфт нашуд. /start")
        return

    order["status"] = "waiting_admin"
    save_orders()

    kb = types.InlineKeyboardMarkup()
    kb.row(
        types.InlineKeyboardButton(
            "✅ Тасдиқ", callback_data=f"approve:{order_id}"
        ),
        types.InlineKeyboardButton(
            "❌ Рад", callback_data=f"reject:{order_id}"
        )
    )

    caption = (
        f"🛒 ФАРМОИШИ НАВ\n\n"
        f"ID: {order_id}\n"
        f"Харидор: {order['name']}\n"
        f"Telegram ID: {order['user_id']}\n"
        f"Username: @{order['username'] or 'нест'}\n"
        f"Game ID/Nickname: {order['game_id']}\n"
        f"Маҳсулот: {order['product']}\n"
        f"Маблағ: {order['price']} сомонӣ\n"
        f"Статус: Интизори санҷиш"
    )

    bot.send_photo(
        ADMIN_ID,
        message.photo[-1].file_id,
        caption=caption,
        reply_markup=kb
    )

    bot.send_message(
        message.chat.id,
        "✅ Расид қабул шуд!\n"
        "Админ пардохтро месанҷад. Лутфан интизор шавед."
    )

@bot.callback_query_handler(func=lambda c: c.data.startswith(("approve:", "reject:")))
def admin_action(call):
    if call.from_user.id != ADMIN_ID:
        bot.answer_callback_query(call.id, "Шумо админ нестед!")
        return

    action, order_id = call.data.split(":", 1)
    order = orders.get(order_id)

    if not order or order["status"] != "waiting_admin":
        bot.answer_callback_query(call.id, "Фармоиш ёфт нашуд ё аллакай коркард шудааст.")
        return

    if action == "approve":
        order["status"] = "approved"
        text = "✅ Пардохти шумо тасдиқ шуд!"
    else:
        order["status"] = "rejected"
        text = "❌ Пардохт тасдиқ нашуд. Лутфан бо админ тамос гиред."

    save_orders()
    bot.send_message(order["user_id"], text)
    bot.answer_callback_query(call.id, "Амалиёт иҷро шуд")
    bot.edit_message_reply_markup(
        call.message.chat.id,
        call.message.message_id,
        reply_markup=None
    )

@bot.message_handler(func=lambda m: m.text == "📦 Фармоишҳои ман")
def my_orders(message):
    found = [
        o for o in orders.values()
        if o["user_id"] == message.from_user.id
    ]

    if not found:
        bot.send_message(message.chat.id, "Шумо ҳоло фармоиш надоред.")
        return

    for o in found[-10:]:
        bot.send_message(
            message.chat.id,
            f"Фармоиш: {o['id']}\n"
            f"Маҳсулот: {o['product']}\n"
            f"Нарх: {o['price']} сомонӣ\n"
            f"Статус: {o['status']}"
        )

@bot.message_handler(func=lambda m: m.text == "☎️ Тамос")
def contact(message):
    bot.send_message(
        message.chat.id,
        "☎️ Барои саволҳо ба администратор муроҷиат кунед."
    )

@app.route("/")
def home():
    return "AM BROTHERS BOT is running!"

@app.route("/webhook", methods=["POST"])
def webhook():
    if request.headers.get("X-Telegram-Bot-Api-Secret-Token") != WEBHOOK_SECRET:
        return "Forbidden", 403

    update = telebot.types.Update.de_json(
        request.get_data().decode("utf-8")
    )
    bot.process_new_updates([update])
    return "OK", 200

@app.route("/health")
def health():
    return "OK", 200

external_url = os.getenv("RENDER_EXTERNAL_URL")
if external_url:
    bot.set_webhook(
        url=external_url.rstrip("/") + "/webhook",
        secret_token=WEBHOOK_SECRET
    )

    
