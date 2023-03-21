## ModelParser
Open a GEDCOM file:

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
Captures and displays everything of a GEDCOM file:

	TreeParser treeParser = new TreeParser();
	File gedcomFile = new File("myFamily.ged");
	List<GedcomTag> gedcomTags = treeParser.parseGedcom(gedcomFile);
	for (GedcomTag tag : gedcomTags) {
	    printAll(0, tag);
	}

by calling this recursive function:

	void printAll(int level, GedcomTag tag) {
	    String str = level++ + " ";
	    if (tag.getId() != null) {
	        str += "@" + tag.getId() + "@ " + tag.getTag();
	    } else {
	        str += tag.getTag();
	        if (tag.getValue() != null) {
	            str += " " + tag.getValue();
	        } else if (tag.getRef() != null) {
	            str += " @" + tag.getRef() + "@";
	        }
	    }
	    System.out.println(str);
	    for (GedcomTag tag2 : tag.getChildren()) {
	        printAll(level, tag2);
	    }
	}