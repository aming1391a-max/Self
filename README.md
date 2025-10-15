# main.py
import asyncio
from datetime import datetime
from pyrogram import Client, filters
from pyrogram.enums import ChatType
from config import API_ID, API_HASH, SESSION_NAME, DEVICE_NAME, UPDATE_DELAY

# --- متغیرهای سراسری برای کنترل وظیفه ساعت ---
time_update_task: asyncio.Task = None
is_clock_enabled = False

# --- تعریف کلاینت (سلف‌بات) ---
app = Client(
    SESSION_NAME,
    api_id=API_ID,
    api_hash=API_HASH,
    device_model=DEVICE_NAME,
    app_version="SelfFree V1.0",
    # تنظیمات زبان و ... برای نمایش پیام‌های Pyrogram در ترمینال
    lang_code="fa",
    system_lang_code="fa"
)

# --- تابع به‌روزرسانی نام با ساعت ---
async def update_time_loop():
    """یک لوپ بی‌نهایت برای به‌روزرسانی نام پروفایل با ساعت."""
    global is_clock_enabled
    while is_clock_enabled:
        try:
            current_time = datetime.now().strftime("%H:%M")
            # نام پروفایل فقط در فیلد first_name قابل به‌روزرسانی است
            new_name = f"👤 | {current_time}"
            
            # دریافت اطلاعات فعلی کاربر
            me = await app.get_me()
            
            # به‌روزرسانی نام فقط در صورتی که تغییر کرده باشد
            if me.first_name != new_name:
                await app.update_profile(
                    first_name=new_name,
                    last_name=me.last_name,  # حفظ نام خانوادگی موجود
                    bio=me.bio  # حفظ بیوگرافی موجود
                )
                print(f"Name updated to: {new_name}")
            
        except Exception as e:
            print(f"Error during time update: {e}")
            
        await asyncio.sleep(UPDATE_DELAY)

# --- پیام‌های تعاملی ورود (نمایش در ترمینال در اجرای اول) ---
# این بخش به صورت تعاملی توسط Pyrogram مدیریت می‌شود و نیازی به کدنویسی ندارد.
# پیام‌های "تبریک 🫡✍️ ورود موفق آمیز 🌍✅️" در ترمینال نمایش داده می‌شود.

# --- ۱. هندلر دستور /start ---
# این دستور صرفاً برای چک کردن وضعیت پس از ورود است.
@app.on_message(filters.command("start") & filters.private & filters.me)
async def start_handler(client, message):
    # اگر bot_token استفاده می‌شد، می‌توانستیم دکمه بسازیم.
    # در اینجا، چون سلف‌بات است و دکمه ورود نیاز نیست، فقط یک پیام وضعیت می‌دهیم.
    await message.edit_text(
        "با سلام 🖐 👋 \nبه ربات سلف خوش آمدی ❤️ \nلحظه های خوبی برای شما آرزو مندیم 🌹 💐\n\n**ربات سلف فعال است.**\nاز دستورات با پیشوند `.` استفاده کنید."
    )

# --- ۲. هندلر .راهنما ---
@app.on_message(filters.command("راهنما", prefixes=".") & filters.me)
async def help_handler(client, message):
    await message.edit_text(
        "پنل راهنما 👋✍️\n"
        "**.ساعت روشن**: فعال کردن به‌روزرسانی نام پروفایل با ساعت فعلی (HH:MM)\n"
        "**.ساعت خاموش**: خاموش کردن به‌روزرسانی ساعت"
    )

# --- ۳. هندلر .ساعت روشن ---
@app.on_message(filters.command("ساعت روشن", prefixes=".") & filters.me)
async def enable_clock_handler(client, message):
    global time_update_task, is_clock_enabled

    if is_clock_enabled:
        await message.edit_text("ساعت قبلاً فعال شده است.")
        return

    is_clock_enabled = True
    # ساخت و اجرای لوپ ساعت به صورت یک وظیفه پس‌زمینه
    time_update_task = asyncio.create_task(update_time_loop())
    
    await message.edit_text("ساعت در نام پروفایل **فعال** شد. ✅")

# --- ۴. هندلر .ساعت خاموش ---
@app.on_message(filters.command("ساعت خاموش", prefixes=".") & filters.me)
async def disable_clock_handler(client, message):
    global time_update_task, is_clock_enabled
    
    if not is_clock_enabled:
        await message.edit_text("ساعت از قبل خاموش است.")
        return

    is_clock_enabled = False
    
    # لغو وظیفه در حال اجرا
    if time_update_task:
        time_update_task.cancel()
        time_update_task = None
    
    # بازیابی نام پروفایل به حالت اولیه (اختیاری)
    try:
        me = await app.get_me()
        # نام را به حالت بدون ساعت برمی‌گردانیم (مثلاً فقط نام اصلی)
        original_name = me.first_name.split('|')[0].strip() if '|' in me.first_name else me.first_name
        
        await app.update_profile(first_name=original_name)
    except Exception as e:
        print(f"Error restoring name: {e}")
        
    await message.edit_text("ساعت در نام پروفایل **غیرفعال** شد. ❌")


# --- اجرای سلف‌بات ---
if __name__ == "__main__":
    print("SelfBot starting... Please follow the instructions in the terminal for login.")
    app.run()
