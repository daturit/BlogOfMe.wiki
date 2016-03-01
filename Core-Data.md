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


**Save data from Core Data.**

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