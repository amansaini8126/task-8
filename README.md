public class Question {
    private String questionText;
    private String[] options;
    private int correctAnswerIndex;

    public Question(String questionText, String[] options, int correctAnswerIndex) {
        this.questionText = questionText;
        this.options = options;
        this.correctAnswerIndex = correctAnswerIndex;
    }

    public void displayQuestion() {
        System.out.println(questionText);
        for (int i = 0; i < options.length; i++) {
            System.out.println((i + 1) + ". " + options[i]);
        }
    }
    import java.util.*;

public class QuizApp {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        List<Question> questions = new ArrayList<>();

        // Add questions
        questions.add(new Question(
                "What is the capital of France?",
                new String[]{"Berlin", "Madrid", "Paris", "Rome"},
                3)); // Paris

        questions.add(new Question(
                "Which language is used for Android development?",
                new String[]{"Swift", "Java", "Kotlin", "Python"},
                3)); // Kotlin

        questions.add(new Question(
                "Who wrote 'Romeo and Juliet'?",
                new String[]{"Charles Dickens", "William Shakespeare", "Leo Tolstoy", "Mark Twain"},
                2)); // Shakespeare

        int score = 0;

        // Loop through questions
        for (int i = 0; i < questions.size(); i++) {
            System.out.println("\nQuestion " + (i + 1) + ":");
            questions.get(i).displayQuestion();

            System.out.print("Your answer (1-4): ");
            int answer = 0;
            try {
                answer = Integer.parseInt(scanner.nextLine());
            } catch (NumberFormatException e) {
                System.out.println("Invalid input. Moving to next question.");
                continue;
            }

            if (answer < 1 || answer > 4) {
                System.out.println("Answer must be between 1 and 4.");
                continue;
            }

            if (questions.get(i).isCorrect(answer)) {
                System.out.println("Correct!");
                score++;
            } else {
                System.out.println("Incorrect.");
            }
        }

        // Final result
        System.out.println("\nQuiz Complete!");
        System.out.println("Your Score: " + score + "/" + questions.size());
    }
}


    public boolean isCorrect(int userAnswer) {
        return userAnswer == correctAnswerIndex;
    }
}
