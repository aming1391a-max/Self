# main.py

import time
import asyncio
from pyrogram import Client, filters
from pyrogram.errors import FloodWait
from pyrogram.types import InlineKeyboardMarkup, InlineKeyboardButton, Message

# وارد کردن تنظیمات از فایل config.py
try:
    from config import API_ID, API_HASH, SESSION_NAME, DEVICE_NAME, UPDATE_DELAY
except ImportError:
    print("❌ خطای پیکربندی: فایل config.py را بررسی و مقادیر API_ID و API_HASH را وارد کنید.")
    exit(1)


# --- متغیرهای سراسری ---
clock_enabled = False
clock_task = None  # برای نگهداری تسک حلقه به‌روزرسانی

# --- مقداردهی اولیه کلاینت ---
# نام دستگاه (Device Name) هنگام ورود برای تلگرام مشخص می‌شود
app = Client(
    SESSION_NAME, 
    api_id=API_ID, 
    api_hash=API_HASH,
    device_model=DEVICE_NAME,
    app_version="SelfFree Bot v1.0",
    lang_code="fa"
)

# --- تابع حلقه به‌روزرسانی ساعت ---

async def update_name_loop(client):
    """حلقه اصلی برای به‌روزرسانی نام پروفایل با ساعت فعلی."""
    global clock_enabled
    
    while clock_enabled:
        try:
            # فرمت ساعت: HH:MM (ساعت:دقیقه)
            current_time = time.strftime("%H:%M") 
            # نام جدید برای پروفایل
            new_name = f"⏰ {current_time}"

            # به‌روزرسانی نام پروفایل
            await client.update_profile(first_name=new_name)
            print(f"Name updated to: {new_name}")

            # صبر کردن تا نوبت به‌روزرسانی بعدی
            await asyncio.sleep(UPDATE_DELAY)

        except FloodWait as e:
            # در صورت دریافت FloodWait، به مدت زمان مشخص شده صبر می‌کند
            print(f"🚨 FloodWait: Waiting for {e.value} seconds.")
            await asyncio.sleep(e.value + 5)
        except Exception as e:
            print(f"❌ An error occurred during name update: {e}")
            await asyncio.sleep(10)


# --- هندلرهای پیام و فرمان‌ها ---

@app.on_message(filters.me & filters.command("start", prefixes="/"))
async def start_handler(client, message):
    """هندلر فرمان /start (برای نمایش اولیه هنگام شروع چت با سلف)"""
    
    # دکمه درخواستی کاربر: "فعالسازی سلف"
    keyboard = InlineKeyboardMarkup([
        [InlineKeyboardButton("✅ فعالسازی سلف", callback_data="activate_self")]
    ])
    
    # متن خوش‌آمدگویی
    welcome_text = (
        "با سلام 🖐 👋\n"
        "به ربات سلف خوش آمدی ❤️\n"
        "لحظه‌های خوبی برای شما آرزومندیم 🌹 💐"
    )
    
    # ارسال پیام با دکمه
    await message.edit(
        welcome_text,
        reply_markup=keyboard
    )
    
    # پیام ورود موفق
    # در واقع Pyrogram لاگین را در ترمینال انجام می‌دهد. ما در اینجا نتیجه نهایی را نمایش می‌دهیم.
    await client.send_message(
        message.chat.id,
        f"**تبریک 🫡✍️ ورود موفق آمیز 🌍✅️**\n\n"
        f"**نام دستگاه سلف:** `{DEVICE_NAME}`\n"
        f"برای دیدن راهنما، `.راهنما` را تایپ کنید."
    )


@app.on_message(filters.me & filters.regex(r"^\.راهنما$"))
async def help_command(client, message):
    """هندلر فرمان .راهنما"""
    
    help_text = (
        "**پنل راهنما 👋✍️**\n\n"
        "**.ساعت روشن** (فعال کردن ساعت در نام)\n"
        "**.ساعت خاموش** (خاموش کردن ساعت)"
    )
    
    await message.edit(help_text)


@app.on_message(filters.me & filters.regex(r"^\.ساعت روشن$"))
async def enable_clock(client, message):
    """هندلر برای روشن کردن قابلیت ساعت."""
    global clock_enabled, clock_task
    
    if not clock_enabled:
        clock_enabled = True
        
        # اگر تسک قبلی وجود داشت (اما غیرفعال بود)، آن را کنسل می‌کنیم (البته در حالت عادی نباید باشد)
        if clock_task:
            clock_task.cancel()
        
        # شروع حلقه به‌روزرسانی در پس‌زمینه
        # asyncio.create_task برای اجرای یک کوروتین در پس‌زمینه استفاده می‌شود
        clock_task = asyncio.create_task(update_name_loop(client))
        
        await message.edit("✅ **قابلیت ساعت روشن شد.**\nنام کاربری شما هر ۱ دقیقه به‌روزرسانی می‌شود.")
    else:
        await message.edit("⏳ **قابلیت ساعت از قبل روشن است.**")


@app.on_message(filters.me & filters.regex(r"^\.ساعت خاموش$"))
async def disable_clock(client, message):
    """هندلر برای خاموش کردن قابلیت ساعت."""
    global clock_enabled, clock_task
    
    if clock_enabled:
        clock_enabled = False
        
        # تلاش برای کنسل کردن تسک در حال اجرا
        if clock_task:
            clock_task.cancel()
            clock_task = None
            
        # برگرداندن نام به حالت قبل از ساعت (اختیاری: برای اینکه نام ساعت دار نماند)
        me = await client.get_me()
        await client.update_profile(first_name=me.first_name)
        
        await message.edit("❌ **قابلیت ساعت خاموش شد.**")
    else:
        await message.edit("🕰️ **قابلیت ساعت از قبل خاموش است.**")


# --- اجرای برنامه ---
if __name__ == "__main__":
    print(f"Self-Bot ({DEVICE_NAME}) is starting...")
    
    # Pyrogram در اولین اجرا به‌صورت خودکار و تعاملی از طریق ترمینال، 
    # شماره تلفن، کد تایید و رمز دومرحله‌ای را از کاربر می‌گیرد.
    
    app.run()
