import telebot
from telebot import types
import config  

bot = telebot.TeleBot(config.TOKEN)

@bot.message_handler(commands=['start'])
def send_welcome(message):
    markup = types.ReplyKeyboardMarkup(resize_keyboard=True)
    btn1 = types.KeyboardButton("Поздороваться")
    btn2 = types.KeyboardButton("О боте")
    markup.add(btn1, btn2)

    bot.send_message(
        message.chat.id,
        f"Привет, {message.from_user.first_name}! Бот запущен.\n"
        "Напиши мне что-нибудь или нажми на кнопку!",
        reply_markup=markup
    )

@bot.message_handler(commands=['help'])
def send_help(message):
    bot.reply_to(
        message,
        "Доступные команды:\n"
        "/start — Запустить бота\n"
        "/help — Справка\n"
        "Любой текст — повторю его за тобой (эхо)."
    )

@bot.message_handler(func=lambda message: True)
def handle_text(message):
    if message.text == "Поздороваться":
        bot.send_message(message.chat.id, "Привет-привет")
    elif message.text == "О боте":
        bot.send_message(message.chat.id, "Я бот,")
    else:
        bot.reply_to(message, f"Эхо: {message.text}")

print("Бот запущен")
bot.infinity_polling()

