# Week-2
Multiple Products 
import java.util.*;

public class Main {

    public static void main(String[] args) {

        ArrayList<Product> products = new ArrayList<>();

        products.add(new Product(1, "Laptop", 55000));
        products.add(new Product(2, "Mobile", 25000));
        products.add(new Product(3, "Headphones", 2000));
        products.add(new Product(4, "Keyboard", 1200));
        products.add(new Product(5, "Mouse", 800));

        System.out.println("===== PRODUCTS =====");

        for (Product p : products) {
            p.display();
        }
    }
}

class Product {

    int id;
    String name;
    double price;

    Product(int id, String name, double price) {
        this.id = id;
        this.name = name;
        this.price = price;
    }

    void display() {
        System.out.println(
            id + ". " + name + " - Rs." + price
        );
    }
}
