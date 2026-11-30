def get_response(message):
    message = message.lower().strip()

    if message in ["hello", "hi", "hey"]:
        return "Hi! Welcome. How can I help you?"
    elif message in ["how are you", "how are you?"]:
        return "I'm fine, thanks! How are you?"
    elif message in ["I'm fine what is your name", "what is your name?"]:
        return "I'm CodeAlpha Bot, a simple rule-based chatbot."
    elif message in ["what can you do", "help"]:
        return "I can respond to greetings, simple questions and goodbye messages."
    elif message in ["thank you", "thanks"]:
        return "You're welcome!"
    elif message in ["bye", "goodbye", "exit"]:
        return "Goodbye! Have a great day."
    else:
        return "Sorry, I don't understand that. Please try another message."

def start_chatbot():
    print("===== CODEALPHA BASIC CHATBOT =====")
    print("Type 'bye' or 'exit' to end the conversation.")

    while True:
        user_message = input("\nYou: ")
        response = get_response(user_message)
        print("Bot:", response)

        if user_message.lower().strip() in ["bye", "goodbye", "exit"]:
            break

if __name__ == "__main__":
    start_chatbot()
