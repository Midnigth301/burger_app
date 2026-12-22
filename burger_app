import java.util.ArrayList;
import java.util.List;
import javafx.application.Application;
import javafx.scene.Scene;
import javafx.scene.control.*;
import javafx.scene.layout.VBox;
import javafx.stage.Stage;

class Ingredient {
	private String name;
	private String category;
	private double price;
	private int calories;
	private boolean required;

	Ingredient(String name, double price, int calories, String category, boolean required) {
		this.name = name;
		this.price = price;
		this.calories = calories;
		this.category = category;
		this.required = required;
	}

	String getName() { return name; }
	String getCategory() { return category; }
	double getPrice() { return price; }
	int getCalories() { return calories; }
	boolean isRequired() { return required; }

	public String toString() {
		return name;
	}
}

class Burger {
	private String name;
	private List<Ingredient> ingredients = new ArrayList<Ingredient>();

	Burger(String name) {
		this.name = name;
	}

	boolean contains(Ingredient item) {
		return ingredients.contains(item);
	}

	boolean add(Ingredient item) {
		if (contains(item)) {
			return false;
		}
		ingredients.add(item);
		return true;
	}

	boolean remove(Ingredient item) {
		if (item.isRequired()) {
			return false;
		}
		return ingredients.remove(item);
	}

	double getPrice() {
		double total = 0;
		for (Ingredient i : ingredients) {
			total = total + i.getPrice();
		}
		return total;
	}

	int getCalories() {
		int total = 0;
		for (Ingredient i : ingredients) {
			total = total + i.getCalories();
		}
		return total;
	}

	String getName() {
		return name;
	}

	List<Ingredient> getIngredients() {
		return new ArrayList<Ingredient>(ingredients);
	}

	String getInfo() {
		String info = name + "\n";
		for (Ingredient i : ingredients) {
			info = info + "- " + i.getName() + "\n";
		}
		return info;
	}
}

public class burger_app extends Application {
	// all ingredients
	private Ingredient bun = new Ingredient("Bun", 1.50, 150, "Bread", true);
	private Ingredient beef = new Ingredient("Beef Patty", 4.00, 250, "Patty", true);
	private Ingredient chicken = new Ingredient("Chicken Patty", 3.50, 220, "Patty", true);
	private Ingredient fish = new Ingredient("Fish Patty", 3.80, 200, "Patty", true);
	private Ingredient lettuce = new Ingredient("Lettuce", 0.50, 5, "Vegetable", false);
	private Ingredient tomato = new Ingredient("Tomato", 0.60, 10, "Vegetable", false);
	private Ingredient onion = new Ingredient("Onion", 0.40, 15, "Vegetable", false);
	private Ingredient cheese = new Ingredient("Cheese", 1.00, 100, "Dairy", false);
	private Ingredient mayo = new Ingredient("Mayonnaise", 0.50, 90, "Sauce", false);

	private Burger burger;

	private ComboBox<String> type = new ComboBox<String>();
	private ListView<Ingredient> current = new ListView<Ingredient>();
	private ComboBox<Ingredient> extras = new ComboBox<Ingredient>();
	private TextField quantity = new TextField("1");
	private TextArea summary = new TextArea();
	private Label feedback = new Label("Please select a burger.");

	private Burger createBurger(String name) {
		Burger b = new Burger(name);
		b.add(bun);
		if (name.equals("Beef Burger")) {
			b.add(beef);
			b.add(onion);
			b.add(cheese);
		} else if (name.equals("Chicken Burger")) {
			b.add(chicken);
			b.add(lettuce);
			b.add(mayo);
		} else {
			b.add(fish);
			b.add(lettuce);
			b.add(cheese);
		}
		return b;
	}

	public void start(Stage stage) {
		type.getItems().addAll("Beef Burger", "Chicken Burger", "Fish Burger");
		extras.getItems().addAll(lettuce, tomato, onion, cheese, mayo);
		current.setPrefHeight(150);
		summary.setEditable(false);

		Button addButton = new Button("Add Ingredient");
		Button removeButton = new Button("Remove Ingredient");
		Button orderButton = new Button("Calculate Order");
		Button clearButton = new Button("Clear");

		type.setOnAction(e -> {
			if (type.getValue() != null) {
				burger = createBurger(type.getValue());
				refresh();
				feedback.setText("Burger selected.");
			}
		});

		addButton.setOnAction(e -> {
			Ingredient item = extras.getValue();
			if (burger == null || item == null) {
				feedback.setText("Please select a burger and an ingredient.");
			} else if (burger.add(item)) {
				refresh();
				feedback.setText("Ingredient added.");
			} else {
				feedback.setText("Ingredient already added.");
			}
		});

		removeButton.setOnAction(e -> {
			Ingredient item = current.getSelectionModel().getSelectedItem();
			if (item == null) {
				feedback.setText("Please select an ingredient to remove.");
			} else if (burger.remove(item)) {
				refresh();
				feedback.setText("Ingredient removed.");
			} else {
				feedback.setText("Bun and patty cannot be removed.");
			}
		});

		orderButton.setOnAction(e -> calculate());

		clearButton.setOnAction(e -> {
			burger = null;
			type.setValue(null);
			extras.setValue(null);
			current.getItems().clear();
			quantity.setText("1");
			summary.setText("");
			feedback.setText("Order cleared.");
		});

		VBox root = new VBox(10);
		root.getChildren().addAll(
				new Label("Select Burger:"), type,
				new Label("Current Ingredients:"), current, removeButton,
				new Label("Extra Ingredients:"), extras, addButton,
				new Label("Quantity (1-5):"), quantity,
				orderButton, clearButton, feedback, summary);

		stage.setTitle("Burger Order");
		stage.setScene(new Scene(root, 400, 700));
		stage.show();
	}

	private void refresh() {
		current.getItems().clear();
		current.getItems().addAll(burger.getIngredients());
		summary.setText("");
	}

	private void calculate() {
		summary.setText("");
		if (burger == null) {
			feedback.setText("Please select a burger.");
			return;
		}
		try {
			int qty = Integer.parseInt(quantity.getText());
			if (qty < 1 || qty > 5) {
				feedback.setText("Quantity must be 1 to 5.");
				return;
			}
			double totalPrice = burger.getPrice() * qty;
			int totalCalories = burger.getCalories() * qty;
			summary.setText(burger.getInfo()
					+ "Quantity: " + qty + "\n"
					+ "Total Price: RM" + String.format("%.2f", totalPrice) + "\n"
					+ "Total Calories: " + totalCalories + " kcal");
			feedback.setText("Order calculated.");
		} catch (NumberFormatException ex) {
			feedback.setText("Please enter a number.");
		}
	}

	public static void main(String[] args) {
		launch(args);
	}
}
