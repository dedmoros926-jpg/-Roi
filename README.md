"""
Простой Telegram-бот на python-telegram-bot v20.x.

Функционал:
- Команда /start отправляет приветственное сообщение с реферальной ссылкой.
- Используется MarkdownV2 для форматирования.
- Добавлена базовая обработка ошибок.
"""

import logging
from html import escape

from telegram import Update
from telegram.constants import ParseMode
from telegram.ext import Application, CommandHandler, ContextTypes

# =========================
# Конфигурация (настройте перед запуском)
# =========================
BOT_TOKEN = "8644280237:AAGAn28JfWw5uf1XY-ut4jeZ_oBIeuJXdpE"  # Токен от @BotFather
REFERRAL_LINK = "https://t.me/SabexVPN_bot?start=ref77DB6tSj"  # Вставьте вашу реферальную ссылку


# Включаем логирование, чтобы видеть ошибки и служебные сообщения в консоли.
logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    level=logging.INFO,
)
logger = logging.getLogger(__name__)


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Обработчик команды /start: отправляет приветствие и кликабельную ссылку."""
    # Экранируем ссылку как URL-параметр для MarkdownV2 на случай спецсимволов.
    safe_link = escape(REFERRAL_LINK, quote=True)

    # Текст по требованиям + небольшое форматирование (жирный шрифт).
    message_text = (
        "👋 *Привет\! Спасибо, что запустили бота\!*\n\n"
        "Чтобы получить доступ к эксклюзивным функциям, перейдите по реферальной ссылке:\n"
        f"[ВАША_РЕФЕРАЛЬНАЯ_ССЫЛКА]({safe_link})\n\n"
        "Удачи\! ✨"
    )

    try:
        # Отправляем сообщение с разметкой MarkdownV2.
        if update.message:
            await update.message.reply_text(
                text=message_text,
                parse_mode=ParseMode.MARKDOWN_V2,
                disable_web_page_preview=True,
            )
    except Exception as exc:  # Базовая обработка ошибок отправки сообщения.
        logger.exception("Не удалось отправить сообщение /start: %s", exc)


async def error_handler(update: object, context: ContextTypes.DEFAULT_TYPE) -> None:
    """Глобальный обработчик ошибок библиотеки python-telegram-bot."""
    logger.error("Произошла ошибка при обработке апдейта: %s", context.error)


def main() -> None:
    """Точка входа: создаёт приложение, регистрирует хендлеры и запускает бота."""
    if BOT_TOKEN == "PASTE_YOUR_BOT_TOKEN_HERE":
        raise ValueError(
            "Укажите реальный BOT_TOKEN в блоке конфигурации перед запуском."
        )

    # Создаём приложение бота.
    app = Application.builder().token(BOT_TOKEN).build()

    # Регистрируем команду /start.
    app.add_handler(CommandHandler("start", start))

    # Регистрируем глобальный обработчик ошибок.
    app.add_error_handler(error_handler)

    # Запускаем polling-режим.
    app.run_polling(allowed_updates=Update.ALL_TYPES)


if __name__ == "__main__":
    main()

# Инструкция по запуску:
# 1) Установите зависимости: pip install "python-telegram-bot>=20,<21"
# 2) Вставьте BOT_TOKEN и REFERRAL_LINK в блоке конфигурации выше.
# 3) Запустите бота: python telegram_bot.py
