# CSC-605-Assignment-2
# Smart Inventory Management System (SIMS)

**Team Members:** Naseem Alniseer, Tim Williams, Dan Daniels  
**Course:** CSC-607 – Final Group Project, Module 2  

---

## Overview
The Smart Inventory Management System (SIMS) is a JavaFX-based desktop application designed to manage inventory items, sales, and reporting.  
This submission (Module 2) delivers an initial software build based on the architecture design created in Assignment 1.

---

## Features Implemented (Module 2)
- Add new products through a dialog form  
- Display product list in the main window  
- Update stock levels through the inventory service  
- GUI styling using JavaFX and CSS  

*(Future versions will include suppliers, reporting, authentication, and database support.)*

---

## Technology Stack
- **Language:** Java 17  
- **Framework:** JavaFX  
- **Version Control:** GitHub  
- **Build/Config:** Java Module System  
- **UI Styling:** CSS  

---

## Project Structure
src/
└─ main/java/
├─ App.java # Entry point
├─ MainController.java # Main UI logic
├─ ProductDialogController.java # Dialog controller
├─ Product.java # Product model class
├─ InventoryService.java # In-memory service for inventory
└─ module-info.java
└─ main/resources/
├─ Main.fxml # Main window layout
├─ ProductDialog.fxml # Dialog layout for adding products
└─ styles.css # Stylesheet
