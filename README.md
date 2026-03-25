using System;
using System.Collections.Generic;

class Program
{
    static List<string> students = new List<string>();

    static void Main()
    {
        while (true)
        {
            Console.Clear();
            Console.WriteLine("=== STUDENT RECORD SYSTEM ===");
            Console.WriteLine("1. Add Student");
            Console.WriteLine("2. View Students");
            Console.WriteLine("3. Delete Student");
            Console.WriteLine("4. Exit");
            Console.Write("Choose: ");

            int choice = Convert.ToInt32(Console.ReadLine());

            switch (choice)
            {
                case 1:
                    AddStudent();
                    break;
                case 2:
                    ViewStudents();
                    break;
                case 3:
                    DeleteStudent();
                    break;
                case 4:
                    return;
                default:
                    Console.WriteLine("Invalid choice!");
                    break;
            }

            Console.WriteLine("\nPress Enter to continue...");
            Console.ReadLine();
        }
    }

    static void AddStudent()
    {
        Console.Write("Enter student name: ");
        string name = Console.ReadLine();
        students.Add(name);
        Console.WriteLine("Student added!");
    }

    static void ViewStudents()
    {
        Console.WriteLine("\n--- Student List ---");
        if (students.Count == 0)
        {
            Console.WriteLine("No students found.");
        }
        else
        {
            for (int i = 0; i < students.Count; i++)
            {
                Console.WriteLine((i + 1) + ". " + students[i]);
            }
        }
    }

    static void DeleteStudent()
    {
        ViewStudents();
        Console.Write("\nEnter number to delete: ");
        int num = Convert.ToInt32(Console.ReadLine());

        if (num > 0 && num <= students.Count)
        {
            students.RemoveAt(num - 1);
            Console.WriteLine("Student deleted!");
        }
        else
        {
            Console.WriteLine("Invalid number!");
        }
    }
}