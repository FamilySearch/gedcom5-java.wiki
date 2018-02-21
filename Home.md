## How to use getPerson method?

The Java FamilySearch Gedcom parser seems a great tool, but is feebly documented.<br>
It's impossible to submit an issue because Issues are disabled.<br>
Ryan Heaton is the person should I email to?

After several attempts I finally came to this code:

	ModelParser mp = new ModelParser();
	File gcFile = new File("myFamily.ged");	
	Gedcom gc = mp.parseGedcom(gcFile);
	List<Person> all = gc.getPeople();
	System.out.println( all.get(5).getId() );
that outputs as expected `I6`.

But the line

	Person dude = gc.getPerson("I6");	// also tried "6" or "@I6@" or every other combination
always ends with

	Exception in thread "main" java.lang.NullPointerException
		at org.folg.gedcom.model.Gedcom.getPerson(Gedcom.java:56)
		at Family.main(Family.java:40)

What I'm doing wrong? 🙄

Michele Salvador (bluelettrico@iol.it)