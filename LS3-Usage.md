Here is some examplary code to show how the LS3 library can be used for querying a directory containing PNML files.


    import java.util.ArrayList;
    import de.andreasschoknecht.LS3.LS3;
    import de.andreasschoknecht.LS3.LS3Document;
    import de.andreasschoknecht.LS3.QueryAllResult;
    import de.andreasschoknecht.LS3.QueryResult;

    public class Main {
	    public static void main(String[] args) {
		    // Testing of LS3 querying
		    LS3 ls3 = new LS3();
		    String model = "<path to model>/<model name>.pnml";
		    QueryAllResult result = ls3.query(<path to model>, model, 25, 0.79f);
		    ArrayList<QueryResult> results = result.getResults();
		
		    for (QueryResult queryResult: results) {
			    System.out.println("-----------------------");
			    System.out.println("Result");
			    System.out.println("-----------------------");
			    ArrayList<LS3Document> resultDocs = queryResult.getResults();
			    for (LS3Document doc: resultDocs)
				    System.out.println(doc.getPNMLPath());
			    System.out.println("-----------------------");
		    }
	    }
    }