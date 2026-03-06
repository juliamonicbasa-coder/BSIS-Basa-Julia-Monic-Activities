Basa, Julia Monic C.
BSIS-1
class Product {
    protected String name;
    protected double price;

    
    public Product(String name, double price) {
        this.name = name;
        if (price > 0) {
            this.price = price;
        } else {
            System.out.println("Price must be greater than zero.");
            this.price = 0;
        }
    }

    
    public double computeDiscount() {
        return price;
    }

    
    public double computeDiscount(double percent) {
        if (percent > 0 && percent <= 100) {
            return price - (price * percent / 100);
        } else {
            System.out.println("Invalid discount percent.");
            return price;
        }
    }

    public String getName() {
        return name;
    }
}


class PerishableProduct extends Product {
    private int daysToExpire;

    public PerishableProduct(String name, double price, int daysToExpire) {
        super(name, price);
        this.daysToExpire = daysToExpire;
    }

    
    @Override
    public double computeDiscount() {
        if (daysToExpire <= 5) {
            return price - (price * 0.20); // 20% discount
        }
        return price;
    }
}

// Main Class
public class Main {
    public static void main(String[] args) {

        Product p1 = new Product("Laptop", 50000);
        Product p2 = new Product("Phone", 30000);
        Product p3 = new Product("Tablet", 20000);
        Product p4 = new Product("Monitor", 15000);
        Product p5 = new Product("Keyboard", 2000);

        Product p6 = new PerishableProduct("Milk", 80, 3);
        Product p7 = new PerishableProduct("Bread", 50, 2);
        Product p8 = new PerishableProduct("Cheese", 120, 7);
        Product p9 = new PerishableProduct("Yogurt", 60, 4);

        // Polymorphism
        Product p10 = new PerishableProduct("Juice", 90, 5);

        // Apply 10% discount to regular products
        System.out.println("Regular Products (10% Discount)");
        System.out.println(p1.getName() + ": " + p1.computeDiscount(10));
        System.out.println(p2.getName() + ": " + p2.computeDiscount(10));
        System.out.println(p3.getName() + ": " + p3.computeDiscount(10));
        System.out.println(p4.getName() + ": " + p4.computeDiscount(10));
        System.out.println(p5.getName() + ": " + p5.computeDiscount(10));

        System.out.println("\nPerishable Products (Automatic Discount)");
        System.out.println(p6.getName() + ": " + p6.computeDiscount());
        System.out.println(p7.getName() + ": " + p7.computeDiscount());
        System.out.println(p8.getName() + ": " + p8.computeDiscount());
        System.out.println(p9.getName() + ": " + p9.computeDiscount());

        
        System.out.println("\nPolymorphism Demonstration (p10)");
        System.out.println(p10.getName() + ": " + p10.computeDiscount());
    }
}
