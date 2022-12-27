# OpenOtherGUI is a method to open interfaces very quickly without the server making an error log and preventing you from clicking on items.
***
`OpenOtherGUI.OpenAnOtherGUI(p, new game());`
***
However, you have to put your GUIs this way in your code.
***
```public class game implements OpenOtherGUI.OpenNewGUI
{
    @Override
    public void executeFunction(Player p)
    {
        Inventory inv = Bukkit.createInventory(null, 18, "Games");

        inv.setItem(0, FastItemStack.create(Material.STONE, "§eItem", 1));

        p.openInventory(inv);
    }
}
```
***