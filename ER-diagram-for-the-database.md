![image](https://github.com/user-attachments/assets/ec418f5d-b961-4928-8b0e-e8dc64032030)

This **ER diagram** represents a relational database for a system that calculates the shortest path between attractions in Copenhagen, while also allowing users to save routes.

### **Main Components:**
1. **User Table**  
   - Stores user information (UserID, Username, PasswordHash, Email, CreatedAt).  
   - Users can save routes and perform search queries.

2. **Attraction Table**  
   - Contains details about attractions (AttractionID, Name, Description, Address, Latitude, Longitude).  
   - Acts as nodes in the pathfinding graph.

3. **Path Table**  
   - Represents direct connections between attractions (PathID, FromAttractionID, ToAttractionID, Distance, TravelTime).  
   - Acts as edges in the pathfinding graph for shortest-path calculations.

4. **SearchQuery Table**  
   - Logs searches made by users (QueryID, UserID, StartAttractionID, EndAttractionID, SearchDate).  
   - Helps track common queries and user behavior.

5. **Route Table**  
   - Stores user-created routes (RouteID, UserID, RouteName, CreatedAt, UpdatedAt).  
   - Users can save custom paths between attractions.

6. **RouteAttraction Table**  
   - Stores ordered attractions in a route (RouteAttractionID, RouteID, AttractionID, StopOrder).  
   - Ensures correct sequence when reopening routes.

### **Key Relationships:**
- **Users** can perform searches (**SearchQuery**) and create routes (**Route**).  
- **Attractions** are linked by **Paths**, which store distance and travel time.  
- **Routes** contain multiple attractions, managed via **RouteAttraction**.

This schema is well-structured for shortest-path algorithms and user-generated routes.