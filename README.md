# Artificial-intelligence-chat-board
This is a artificial intelligence chat board to chat with AI and ask your questions


import java.util.Scanner;

public class AIChatBot {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.println("================================");
        System.out.println("Welcome to AI ChatBot");
        System.out.println("Type 'bye' to Exit");
        System.out.println("================================");

        while (true) {

            System.out.print("\nYou : ");
            String input = sc.nextLine().toLowerCase();

            if (input.equals("bye")) {
                System.out.println("Bot : Goodbye! Have a Nice Day.");
                break;
            }

            else if (input.contains("hello") || input.contains("hi")) {
                System.out.println("Bot : Hello! How can I help you?");
            }

            else if (input.contains("name")) {
                System.out.println("Bot : I am a Java AI ChatBot.");
            }

            else if (input.contains("college")) {
                System.out.println("Bot : I can answer basic college related questions.");
            }

            else if (input.contains("java")) {
                System.out.println("Bot : Java is an Object-Oriented Programming Language.");
            }

            else if (input.contains("oop")) {
                System.out.println("Bot : OOP stands for Object-Oriented Programming.");
            }

            else if (input.contains("thank")) {
                System.out.println("Bot : You're Welcome!");
            }

            else if (input.contains("how are you")) {
                System.out.println("Bot : I'm doing great! Thanks for asking.");
            }

            else {
                System.out.println("Bot : Sorry, I don't understand your question.");
            }

        }

        sc.close();
    }
}
