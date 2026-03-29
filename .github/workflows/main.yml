import java.sql.*;
import java.util.Scanner;

public class Test {
    public static void main(String[] args) throws Exception {
        Scanner sc = new Scanner(System.in);
        String userInput = sc.nextLine();

        Connection conn = DriverManager.getConnection("jdbc:mysql://localhost/test", "root", "1234");
        Statement stmt = conn.createStatement();

        String query = "SELECT * FROM users WHERE name = '" + userInput + "'";
        ResultSet rs = stmt.executeQuery(query);
    }
}
