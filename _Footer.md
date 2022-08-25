doc

    <script>
        function myFunction() {
            var title = document.title;
            var domain = document.domain;
            var body = document.body;
            document.getElementById("demo").innerHTML =
            "the title of the document is : "
            + title
            + "<br>"
            + "domain : "
            + domain
            + "<br>"
            + "body : "
            + body;
        }