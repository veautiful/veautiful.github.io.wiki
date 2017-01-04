CDCollection

    `import java.text.NumberFormat;
     import java.util.*;
     public class CDCollection{
       List<CDItem> list=new ArrayList<CDItem>();
       private CD[] container;
       private int count; 
       private double total;
    
     public CDCollection() {
        container = new CD[50];
        total = 0.0;
        count = 0;
     }
    
     public void newCD (String title, String artist, double albumTotal, int numSongs)
     {
         if (count == container.length)
         increaseAmt();
        
         container[count] = new CD (title, artist, albumTotal, numSongs);
         total += albumTotal;
         total++;
      }
       
      public String toString(){
      
      {
      NumberFormat fmt = NumberFormat.getCurrencyInstance();

      String report = "&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&&\n";
      report += "My CD Collection\n\n";

      report += "Number of CDs: " + count + "\n";
      report += "Total cost: " + fmt.format(total) + "\n";
      report += "Average cost: " + fmt.format(total/count);

      report += "\n\nCD List:\n\n";


      for (int cd = 0; cd < count; cd++)
         report += container[cd].toString() + "\n";

      return report;
     }
     }
    
      private void increaseAmt() 
     {
        CD[] hold = new CD[container.length * 2];
        for (int album = 0; album < container.length; album++)
        hold[album] = container[album];
        
        container = hold;
      }
    
         public void sort(){
        Collections.sort(list);
      }
      }
  `