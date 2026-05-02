 from aiogram import Bot, Dispatcher, types
from aiogram.types import ReplyKeyboardMarkup, KeyboardButton, InlineKeyboardMarkup, InlineKeyboardButton
from aiogram.utils import executor
import re

API_TOKEN = "8344232843:AAHnakVFXsI3ZQ2RcFs5x1zJ-NLlUzSmvkw"

ADMIN_ID = 1974237790

OTP_GROUP_LINK = Es"https://t.me/+uARwQOeCPEs2YjM1
"
Otp_group_id=-1003825846951 

bot = Bot(token=API_TOKEN)
dp = Dispatcher(bot)

# storage
numbers_db = {}
user_active = {}

# flag function
def get_flag(country):
    flags = {
        "bangladesh": "🇧🇩",
        "india": "🇮🇳",
        "germany": "🇩🇪",
        "ghana": "🇬🇭"
    }
    return flags.get(country.lower(), "🌍")

# clean numbers
def extract_numbers(text):
    return re.findall(r"\+?\d{8,15}", text)

# main menu
def main_menu():
    kb = ReplyKeyboardMarkup(resize_keyboard=True)
    kb.add("📱 Get Number")
    kb.add("🔄 Restart", "👁 OTP GROUP")
    return kb

# service menu
def service_menu():
    kb = InlineKeyboardMarkup(row_width=2)
    kb.add(
        InlineKeyboardButton("Facebook", callback_data="srv_facebook"),
        InlineKeyboardButton("WhatsApp", callback_data="srv_whatsapp"),
        InlineKeyboardButton("Telegram", callback_data="srv_telegram"),
        InlineKeyboardButton("TikTok", callback_data="srv_tiktok"),
        InlineKeyboardButton("Google", callback_data="srv_google"),
    )
    return kb

# country menu
def country_menu(service):
    kb = InlineKeyboardMarkup(row_width=2)
    if service in numbers_db:
        for country in numbers_db[service]:
            kb.add(InlineKeyboardButton(
                f"{get_flag(country)} {country.title()}",
                callback_data=f"ct_{service}_{country}"
            ))
    return kb

# number menu
def number_menu(nums, service, country):
    kb = InlineKeyboardMarkup()
    for i, num in enumerate(nums):
        kb.add(InlineKeyboardButton(f"📱 {num}", callback_data=f"copy_{num}"))
    kb.add(InlineKeyboardButton("🔄 Change Number", callback_data=f"change_{service}_{country}"))
    kb.add(InlineKeyboardButton("🔙 Back", callback_data="back"))
    return kb

# start
@dp.message_handler(commands=['start'])
async def start(msg: types.Message):
    await msg.answer("👋 Welcome", reply_markup=main_menu())

# buttons
@dp.message_handler(lambda m: m.text == "📱 Get Number")
async def get_number(msg: types.Message):
    await msg.answer("👇 Choose Service", reply_markup=service_menu())

@dp.message_handler(lambda m: m.text == "🔄 Restart")
async def restart(msg: types.Message):
    await msg.answer("✅ Restarted", reply_markup=main_menu())

@dp.message_handler(lambda m: m.text == "👁 OTP GROUP")
async def otp(msg: types.Message):
    await msg.answer(f"Join OTP Group:\n{OTP_GROUP_LINK}")

# service click
@dp.callback_query_handler(lambda c: c.data.startswith("srv_"))
async def service_select(call: types.CallbackQuery):
    service = call.data.split("_")[1]
    await call.message.answer("🌍 Select Country", reply_markup=country_menu(service))

# country click
@dp.callback_query_handler(lambda c: c.data.startswith("ct_"))
async def country_select(call: types.CallbackQuery):
    _, service, country = call.data.split("_")

    if service not in numbers_db or country not in numbers_db[service]:
        await call.answer("No numbers", show_alert=True)
        return

    nums = numbers_db[service][country][:2]

    if not nums:
        await call.answer("Empty", show_alert=True)
        return

    # remove from db
    numbers_db[service][country] = numbers_db[service][country][2:]

    user_active[call.from_user.id] = (service, country, nums)

    await call.message.answer(
        f"{get_flag(country)} {country.title()}",
        reply_markup=number_menu(nums, service, country)
    )

# copy number
@dp.callback_query_handler(lambda c: c.data.startswith("copy_"))
async def copy_number(call: types.CallbackQuery):
    num = call.data.split("_")[1]
    await call.answer(f"Copied:\n{num}", show_alert=True)

# change number
@dp.callback_query_handler(lambda c: c.data.startswith("change_"))
async def change(call: types.CallbackQuery):
    _, service, country = call.data.split("_")
if service not in numbers_db or country not in numbers_db[service]:
        await call.answer("No more numbers", show_alert=True)
        return

    nums = numbers_db[service][country][:2]

    if not nums:
        await call.answer("Empty", show_alert=True)
        return

    numbers_db[service][country] = numbers_db[service][country][2:]

    await call.message.answer(
        f"🔄 New Numbers\n{get_flag(country)} {country}",
        reply_markup=number_menu(nums, service, country)
    )

# back
@dp.callback_query_handler(lambda c: c.data == "back")
async def back(call: types.CallbackQuery):
    await call.message.answer("👇 Choose Service", reply_markup=service_menu())

# admin add
@dp.message_handler(lambda m: m.text.startswith("/addnum"))
async def addnum(msg: types.Message):
    if msg.from_user.id != ADMIN_ID:
        return

    try:
        parts = msg.text.split("\n")
        header = parts[0].split()

        service = header[1].lower()
        country = header[2].lower()

        nums = extract_numbers(msg.text)

        numbers_db.setdefault(service, {})
        numbers_db[service].setdefault(country, [])

        numbers_db[service][country].extend(nums)

        await msg.reply(f"✅ Added {len(nums)} numbers to {service} {country}")

    except:
        await msg.reply("❌ Format error")

if name == "main":
    executor.start_polling(dp, skip_updates=True)
