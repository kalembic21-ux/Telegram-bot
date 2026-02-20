import logging
import sqlite3
from aiogram import Bot, Dispatcher, types
from aiogram.types import InlineKeyboardMarkup, InlineKeyboardButton
from aiogram.utils import executor

# =============================
# 🔴 EDIT THESE (use environment vars in production!)
BOT_TOKEN = "YOUR_NEW_TOKEN_HERE"
ADMIN_ID = 123456789
# =============================

logging.basicConfig(level=logging.INFO)

bot = Bot(token=BOT_TOKEN)
dp = Dispatcher(bot)

# =============================
# DATABASE
# =============================

conn = sqlite3.connect("bebadigital.db")
cursor = conn.cursor()

cursor.execute("""
CREATE TABLE IF NOT EXISTS orders (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    username TEXT,
    game TEXT,
    player_id TEXT,
    package TEXT,
    payment_method TEXT,
    status TEXT
)
""")
conn.commit()

# =============================
# TEMP USER DATA
# =============================

user_data = {}

# =============================
# START
# =============================

@dp.message_handler(commands=['start'])
async def start(message: types.Message):
    keyboard = InlineKeyboardMarkup(row_width=1)
    keyboard.add(
        InlineKeyboardButton("🎮 Free Fire", callback_data="game_freefire"),
        InlineKeyboardButton("🎮 PUBG", callback_data="game_pubg")
    )

    await message.answer(
        "🔥 Welcome to BEBADIGITAL 🔥\n\nSelect Game:",
        reply_markup=keyboard
    )

# =============================
# GAME SELECT
# =============================

@dp.callback_query_handler(lambda c: c.data.startswith("game_"))
async def select_game(callback_query: types.CallbackQuery):
    game = callback_query.data.split("_")[1]
    user_data[callback_query.from_user.id] = {"game": game}

    await bot.send_message(
        callback_query.from_user.id,
        "Enter your Player ID:"
    )

# =============================
# RECEIVE PLAYER ID
# =============================

@dp.message_handler(lambda message: message.from_user.id in user_data and "player_id" not in user_data[message.from_user.id])
async def get_player_id(message: types.Message):
    user_data[message.from_user.id]["player_id"] = message.text

    keyboard = InlineKeyboardMarkup(row_width=1)
    keyboard.add(
        InlineKeyboardButton("100 Diamonds - 100 ETB", callback_data="pkg_100"),
        InlineKeyboardButton("310 Diamonds - 300 ETB", callback_data="pkg_310")
    )

    await message.answer("Select Package:", reply_markup=keyboard)

# =============================
# PACKAGE SELECT
# =============================

@dp.callback_query_handler(lambda c: c.data.startswith("pkg_"))
async def select_package(callback_query: types.CallbackQuery):
    package = callback_query.data.split("_")[1]
    user_data[callback_query.from_user.id]["package"] = package

    keyboard = InlineKeyboardMarkup(row_width=1)
    keyboard.add(
        InlineKeyboardButton("💳 Telebirr", callback_data="pay_telebirr"),
        InlineKeyboardButton("🏦 Bank Transfer", callback_data="pay_bank")
    )

    await bot.send_message(
        callback_query.from_user.id,
        "Select Payment Method:",
        reply_markup=keyboard
    )

# =============================
# PAYMENT SELECT
# =============================

@dp.callback_query_handler(lambda c: c.data.startswith("pay_"))
async def select_payment(callback_query: types.CallbackQuery):
    payment = callback_query.data.split("_")[1]
    data = user_data[callback_query.from_user.id]

    data["payment_method"] = payment

    # Save to database
    cursor.execute("""
    INSERT INTO orders (user_id, username, game, player_id, package, payment_method, status)
    VALUES (?, ?, ?, ?, ?, ?, ?)
    """, (
        callback_query.from_user.id,
        callback_query.from_user.username,
        data["game"],
        data["player_id"],
        data["package"],
        payment,
        "Pending"
    ))
    conn.commit()

    # Send to admin
    await bot.send_message(
        ADMIN_ID,
        f"📦 NEW ORDER\n\n"
        f"User: @{callback_query.from_user.username}\n"
        f"Game: {data['game']}\n"
        f"Player ID: {data['player_id']}\n"
        f"Package: {data['package']}\n"
        f"Payment: {payment}\n"
        f"Status: Pending"
    )

    await bot.send_message(
        callback_query.from_user.id,
        "✅ Order Created!\n\n"
        "Send payment screenshot to admin.\n"
        "After confirmation, your top-up will be processed."
    )

    user_data.pop(callback_query.from_user.id)

# =============================
# RUN BOT
# =============================

if __name__ == '__main__':
    executor.start_polling(dp, skip_updates=True)
