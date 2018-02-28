## ModelParser
Open a Gedcom file:

	File f = new File("myFamily.ged");	
	ModelParser mp = new ModelParser();
	Gedcom gc = mp.parseGedcom(f);
List all persons name:

	List<Person> all = gc.getPeople();
	for( Person one : all ) {
	    System.out.println( one.getNames().get(0).getDisplayValue() );
	}
Get one person by id and list all events:

	gc.createIndexes();
	Person p = gc.getPerson("I1");
	List<EventFact> eList = p.getEventsFacts();
	for( EventFact e : eList ) {
	  System.out.println( e.getDisplayType() +": "+ e.getValue() +" "+ e.getDate() +" "+ e.getPlace() );
	}

---
## TreeParser
Capture and display everything within a Gedcom file:

	File f = new File("myFamily.ged");
	TreeParser tp = new TreeParser();
	List<GedcomTag> gtList = tp.parseGedcom(f);
	for( GedcomTag gt : gtList )
	  display(gt);	
Calling this recursive function:

	static void display( GedcomTag gt ) {
	  System.out.print( gt.getTag() + ": " );
	  if( gt.getValue() != null )
	    System.out.println( gt.getValue() );
	  else if( gt.getId() != null )
	    System.out.println( gt.getId() );
	  else if( gt.getRef() != null )
	    System.out.println( gt.getRef() );
	  List<GedcomTag> gtList2 = gt.getChildren();
	  for( GedcomTag gt2 : gtList2 )
	    display( gt2 );
	}
