# InventoryApp_CS360_KimCortez
For this course, I developed an Inventory Management App designed to help users track items, adjust quantities, and receive alerts when stock runs low. The main user need addressed was efficient and simple inventory control for small businesses or individuals managing supplies.

The app required several key screens to support these needs: a login screen for security, an inventory grid screen to display items and quantities, and an SMS permission screen that allows the app to send low-stock alerts when items fall below five units. Each design decision kept the user in mind by focusing on clarity, simplicity, and accessibility. Features like column headers, clear labels, and feedback messages ensured a user-centered experience.

When coding, I took a step-by-step approach—starting with the UI layouts, then linking functionality through Java classes, and finally adding logic for inventory updates and SMS alerts. I used strategies like breaking the app into small, testable components and reusing modular code, which kept the project manageable. These techniques will continue to help me on larger projects in the future.

Testing was done by running the app in the Android Emulator and manually verifying each feature, such as logging in, updating item counts, and sending test alerts. This process was important because it confirmed functionality and revealed where adjustments were needed, like fixing grid layouts or permission handling.

One challenge I faced was setting up SMS permissions and alerts. Android requires runtime permission handling, which I added to my app so users are prompted to allow or deny SMS use. While I did not fully implement sending an actual SMS, I was able to build the permission flow and the alert logic that would notify a user when an item’s quantity was low. This helped me understand how Android manages sensitive permissions and prepared me for adding full SMS functionality in the future.

Overall, I was most successful in demonstrating my ability to connect a user-centered UI with working backend logic. The low-stock SMS alert feature is a good example of tying user needs directly into the app’s functionality, showcasing both my design and development skills.
