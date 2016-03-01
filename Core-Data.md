**As you’ll see shortly, Core Data comes with its own vocabulary. Here’s a quick rundown of some of the terms you’ll commonly encounter:**

* An entity is a class definition in Core Data. The classic example is an Employee or a Company. In a relational database, an entity corresponds to a table.
* An attribute is a piece of information attached to a particular entity. For example, an Employee entity could have attributes for the employee’s name, position and salary. In a database, an attribute corresponds to a particular field in a table.
* A relationship is a link between multiple entities. In Core Data, relationships between two entities are called to-one relationships, while those between one and many entities are called to-many relationships. For example, a Manager can have a to-many relationship with a set of employees, whereas an individual Employee will have a to-one relationship with his manager.


**NSManagedObject** represents a single object stored in Core Data—you must use it to create, edit, save and delete from your Core Data persistent store. As you’ll see shortly, **NSManagedObject** is a shape-shifter. It can take the form of any entity in your data model, appropriating whatever attributes and relationships you defined.

    //Change “names” to “people” and [String] to [NSManagedObject]
    var people = [NSManagedObject]()


    //Replace both UITableViewDataSource methods
    func tableView(tableView: UITableView,
      numberOfRowsInSection section: Int) -> Int {
        return people.count
    }
 
    func tableView(tableView: UITableView,
      cellForRowAtIndexPath
      indexPath: NSIndexPath) -> UITableViewCell {
 
        let cell = tableView.dequeueReusableCellWithIdentifier("Cell")
        let person = people[indexPath.row]
 
        cell!.textLabel!.text = person.valueForKey("name") as? String
        return cell!
    }


**Save data to Core Data.**

    func saveName(name: String) {
      //1
      let appDelegate =
      UIApplication.sharedApplication().delegate as! AppDelegate
      let managedContext = appDelegate.managedObjectContext
 
      //2
      let entity =  NSEntityDescription.entityForName("Person", inManagedObjectContext:managedContext)
      let person = NSManagedObject(entity: entity!, insertIntoManagedObjectContext: managedContext)
 
      //3
      person.setValue(name, forKey: "name")
 
      //4
      do {
        try managedContext.save()
      //5
        people.append(person)
      } catch let error as NSError  {
          print("Could not save \(error), \(error.userInfo)")
      }
    }

**This is where Core Data kicks in! Here’s what the code does:**

1. Before you can save or retrieve anything from your Core Data store, you first need to get your hands on an NSManagedObjectContext. You can think of a managed object context as an in-memory “scratchpad” for working with managed objects.Think of saving a new managed object to Core Data as a two-step process: first, you insert a new managed object into a managed object context; then, after you’re happy with your shiny new managed object, you “commit” the changes in your managed object context to save it to disk.Xcode has already generated a managed object context as part of the new project’s template – remember, this only happens if you check the Use Core Data checkbox at the beginning. This default managed object context lives as a property of the application delegate. To access it, you first get a reference to the app delegate.

2. You create a new managed object and insert it into the managed object context. You can do this in one step with NSManagedObject’s designated initializer: init(entity:insertIntoManagedObjectContext:).You may be wondering what an NSEntityDescription is all about. Recall that earlier, I called NSManagedObject a “shape-shifter” class because it can represent any entity. An entity description is the piece that links the entity definition from your data model with an instance of NSManagedObject at runtime.

3. With an NSManagedObject in hand, you set the name attribute using key-value coding. You have to spell the KVC key (“name” in this case) exactly as it appears on your data model, otherwise your app will crash at runtime.

4. You commit your changes to person and save to disk by calling save on the managed object context. Note that save can throw an error, which is why you call it using the try keyword and within a do block.

5. Congratulations! Your new managed object is now safely ensconced in your Core Data persistent store. Still within the do block, insert the new managed object into the people array so that it shows up in the table view when it reloads.


**Fetching from Core Data**

    override func viewWillAppear(animated: Bool) {
      super.viewWillAppear(animated)
 
      //1
      let appDelegate = UIApplication.sharedApplication().delegate as! AppDelegate
      let managedContext = appDelegate.managedObjectContext
 
      //2
      let fetchRequest = NSFetchRequest(entityName: "Person")
 
      //3
      do {
        let results =
          try managedContext.executeFetchRequest(fetchRequest)
        people = results as! [NSManagedObject]
      } catch let error as NSError {
        print("Could not fetch \(error), \(error.userInfo)")
      }
    }