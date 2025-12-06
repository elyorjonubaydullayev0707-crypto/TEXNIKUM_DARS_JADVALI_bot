import telebot
import json
from telebot import types

TOKEN = "8244061761:AAEprFbO9VxvMT42tDz-WGrsQ_YT77SqaQw"
ADMIN_ID = 7774999407

bot = telebot.TeleBot(TOKEN)

def load_db():
    try:
        with open("db.json","r") as f:
            return json.load(f)
    except:
        return {"jadval":"","yangiliklar":[],"kitoblar":[]}

def save_db(db):
    with open("db.json","w") as f:
        json.dump(db,f,ensure_ascii=False,indent=2)

@bot.message_handler(commands=['start'])
def start(msg):
    kb = types.ReplyKeyboardMarkup(resize_keyboard=True)
    kb.add("Dars jadvali","Yangiliklar","Kutubxona")
    if msg.from_user.id == ADMIN_ID:
        kb.add("Admin panel")
    bot.send_message(msg.chat.id,"Assalomu alaykum!",reply_markup=kb)

@bot.message_handler(func=lambda m: m.text=="Dars jadvali")
def jadval(msg):
    db = load_db()
    bot.send_message(msg.chat.id, db.get("jadval","Hozircha yo‘q"))

@bot.message_handler(func=lambda m: m.text=="Yangiliklar")
def yangilik(msg):
    db = load_db()
    y = "\n\n".join(db.get("yangiliklar",[]))
    bot.send_message(msg.chat.id, y if y else "Yangiliklar yo‘q")

@bot.message_handler(func=lambda m: m.text=="Kutubxona")
def kitob(msg):
    db = load_db()
    k = "\n".join(db.get("kitoblar",[]))
    bot.send_message(msg.chat.id, k if k else "Kitoblar yo‘q")

@bot.message_handler(func=lambda m: m.text=="Admin panel")
def admin(msg):
    kb = types.ReplyKeyboardMarkup(resize_keyboard=True)
    kb.add("Jadval qo‘shish","Yangilik qo‘shish","Kitob qo‘shish","Ortga")
    bot.send_message(msg.chat.id,"Admin panel",reply_markup=kb)

@bot.message_handler(func=lambda m: m.text=="Ortga")
def back(msg):
    start(msg)

@bot.message_handler(func=lambda m: m.text=="Jadval qo‘shish")
def set_jadval(msg):
    bot.send_message(msg.chat.id,"Yangi dars jadvalini yuboring:")
    bot.register_next_step_handler(msg, save_jadval)

def save_jadval(msg):
    db = load_db()
    db["jadval"] = msg.text
    save_db(db)
    bot.send_message(msg.chat.id,"Jadval saqlandi!")

@bot.message_handler(func=lambda m: m.text=="Yangilik qo‘shish")
def set_yangilik(msg):
    bot.send_message(msg.chat.id,"Yangilik matnini yuboring:")
    bot.register_next_step_handler(msg, save_yangilik)

def save_yangilik(msg):
    db = load_db()
    db["yangiliklar"].append(msg.text)
    save_db(db)
    bot.send_message(msg.chat.id,"Yangilik saqlandi!")

@bot.message_handler(func=lambda m: m.text=="Kitob qo‘shish")
def set_kitob(msg):
    bot.send_message(msg.chat.id,"Kitob nomini yuboring:")
    bot.register_next_step_handler(msg, save_kitob)

def save_kitob(msg):
    db = load_db()
    db["kitoblar"].append(msg.text)
    save_db(db)
    bot.send_message(msg.chat.id,"Kitob saqlandi!")

bot.polling()
