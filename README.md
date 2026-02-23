import telebot
import random   
# Замени 'TOKEN' на токен твоего бота
# Этот токен ты получаешь от BotFather, чтобы бот мог работать
bot = telebot.TeleBot("TOKEN")
fakts = ("Некоторые предметы разлагаются больше 1000 лет", "Лишайники долгое время могут обходиться без воды ", "В Тихом океане есть мусорное пятно, площадь которого достигает 1,5 млн км², что больше площади большинства стран мира.")
@bot.message_handler(commands=['start'])
def send_welcome(message):
    bot.reply_to(message, "Привет! Я твой Telegram бот эколог, я смогу рассказть вам о экологии. Если хочешь чего то напиши: fakt, mem или pererabotka")

@bot.message_handler(commands=['факты'])
def send_hello(message):
    bot.reply_to(message, ranom.choise(fakts))

@bot.message_handler(commands=['мемы'])
def send_bye(message):
    bot.reply_to(message, ranom.choise(mems))

@bot.message_handler(commands=['переработка'])
def send_bye(message):
    bot.reply_to(message, "Есть некоторые виды переработки такие как сжигание и биологическая. Самая безопасная это биологическая в которой используют биопереработке относят компостирование, вермикомпостирование, управляемую ферментацию и метод анаэробного брожения (с помощью бактерий).Самая опасная это - сжигание ведь мусор нагревают до высоких температур с ограниченным доступом кислорода, в результате чего образуется синтез-газ, который можно использовать как топливо или сырьё для химической промышленности.  ")



@bot.message_handler(func=lambda message: True)
def echo_all(message):
    bot.reply_to(message, message.text)

bot.polling()
