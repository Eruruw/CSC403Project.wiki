# Inventory
The inventory is a stackable system where each item can have a unique stackable amount. "Inventory.cs" creates the inventory and handles adding and subtracting items from the inventory. The Subitem method finds the stack with the lowest amount to subtract from.

    public class InventorySystem
    {
        public static bool InvFull = false;

        private const int MAXIMUM_SLOTS_IN_INVENTORY = 10;
        public readonly List<InventoryRecord> InventoryRecords = new List<InventoryRecord>();

        public void AddItem(ObtainableItem item, int quantityToAdd)
        {
            while (quantityToAdd > 0)
            {
                // If an object of this item type already exists in the inventory, and has room to stack more items,
                // then add as many as we can to that stack.
                if (InventoryRecords.Exists(x => (x.InventoryItem.ID == item.ID) && (x.Quantity < item.MaximumStackableQuantity)))
                {
                    // Get the item we're going to add quantity to
                    InventoryRecord inventoryRecord = InventoryRecords.First(x => (x.InventoryItem.ID == item.ID) && (x.Quantity < item.MaximumStackableQuantity));
                    // Calculate how many more can be added to this stack
                    int maximumQuantityYouCanAddToThisStack = (item.MaximumStackableQuantity - inventoryRecord.Quantity);
                    // Add to the stack (either the full quanity, or the amount that would make it reach the stack maximum)
                    int quantityToAddToStack = Math.Min(quantityToAdd, maximumQuantityYouCanAddToThisStack);
                    inventoryRecord.AddToQuantity(quantityToAddToStack);
                    // Decrease the quantityToAdd by the amount we added to the stack.
                    // If we added the total quantityToAdd to the stack, then this value will be 0, and we'll exit the 'while' loop.
                    quantityToAdd -= quantityToAddToStack;
                }
                else
                {
                    // We don't already have an existing inventoryRecord for this ObtainableItem object,
                    // so, add one to the list, if there is room.
                    if (InventoryRecords.Count < MAXIMUM_SLOTS_IN_INVENTORY)
                    {
                        // Don't set the quantity value here.
                        // The 'while' loop will take us back to the code above, which will add to the quantity.
                        InventoryRecords.Add(new InventoryRecord(item, 0));
                    }
                    else
                    {
                        InvFull = true;
                    }
                }
            }
        }
        public void SubItem(ObtainableItem item)
        {
            if (InventoryRecords.Exists(x => (x.InventoryItem.Name == item.Name) && (x.Quantity > 0)))
            { 
                InventoryRecord healthPotionStack = InventoryRecords
                    .Where(x => x.InventoryItem.Name == "Health Potion" && x.Quantity > 0)
                    .OrderBy(x => x.Quantity)
                    .FirstOrDefault();
                healthPotionStack.SubToQuantity(1);
                if (healthPotionStack.Quantity == 0)
                {
                    InventoryRecords.RemoveAll(x => x.InventoryItem.Name == "Health Potion" && x.Quantity == 0);
                }
            }
        }

        public class InventoryRecord
        {
            public ObtainableItem InventoryItem { get; set; }
            public int Quantity { get; set; }
            public string ItemName { get; internal set; }

            public InventoryRecord(ObtainableItem item, int quantity)
            {
                InventoryItem = item;
                Quantity = quantity;
            }
            public void AddToQuantity(int amountToAdd)
            {
                Quantity += amountToAdd;
            }

            public void SubToQuantity(int amountToSub)
            { 
                Quantity -= amountToSub;
            }
        }
    }
***
# Obtainable Item
Each item in the game must have its own class that inherits from ObtainableItem. The ObtainableItem class gives each item a unique ID and a default max stackable quantity of 1.

    public abstract class ObtainableItem
    {
        public Guid ID { get; set; }
        public string Name { get; set; }
        public int MaximumStackableQuantity { get; set; }
        protected ObtainableItem()
        {
            ID = new Guid();
            MaximumStackableQuantity = 1;
        }
    }

# Item Class

As stated above, each item needs its own class. Inside the class Potion, it is given a name that can be used to find separate stacks of the same name. Also, the maximum stackable quantity for individual items can be adjusted.  

    public class Potion : ObtainableItem
    {
        public Potion()
        {
            Name = "Health Potion";
            MaximumStackableQuantity = 10;
        }
    } 