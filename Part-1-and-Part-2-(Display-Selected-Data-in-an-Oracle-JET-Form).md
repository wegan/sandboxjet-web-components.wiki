My notes on the training content published on https://github.com/geertjanw/ojet-training. Text that follows is copied from there.

The purpose of this script is to show how to put together a CRUD scenario in an [Oracle JET](https://www.oracle.com/webfolder/technetwork/jet/index.html) application, supported by Web Components.

**Troubleshooting:** If you run into problems, go here for the completed source files: [bit.ly/learn-jet-result](http://bit.ly/learn-jet-result)

The application you'll create in this workshop will look as follows:

--weganTODO update screenshot

<table><tr><td>   
<img src="readmeImages/Screen%20Shot%202018-06-24%20at%2022.35.42.png" alt="alt text" width="500" height="420">
</td></tr></table>



## Part 1: Get Started

All the activities in this section should be done on the command line in a Terminal window.

### (a) Getting the Node Package Manager

Node.js is a JavaScript runtime, which provides 'npm', that is, the Node Package Manager, that you will use in the sections that follow to set up the environment that you need.

To verify the Node Package Manager is installed, run the following, which should show you the version of the Node Package Manager:

```js #button { border: none; }
npm - v;
```

If version 5.6.0 or higher is not shown, you need to install the latest LTS version of Node.

Download and install the latest LTS version of Node from http://nodejs.org.

### (b) Getting Oracle JET

In this part, you install the Oracle JET command-line interface.

1. Install the Oracle JET command-line interface:

```js #button { border: none; }
npm install -g @oracle/ojet-cli
```

2. Run the following to check installation succeeded and to see the available commands:

```js #button { border: none; }
ojet help
```

You should see this:

<table><tr><td>   
<img src="readmeImages/Screen%20Shot%202018-06-22%20at%2022.47.54.png" alt="alt text" width="400" height="250">
</td></tr></table>

3. Run the following to check that you have the correct version of Oracle JET:

```js #button { border: none; }
ojet --version
```

You should see this:

```html #button { border: none; }
Oracle JET Command Line Interface, version: 6.2.0
```

**Tip:** If the above shows that you have an **earlier** version of the Oracle JET command-line interface, i.e., below 6.2.0, please reinstall, using the command in step 1 above to do so.

You are now ready to get started with Oracle JET!

### (c) Creating an Oracle JET Application

1. Run the following in the terminal:

```js #button { border: none; }
ojet create EmployeeManager --template=navdrawer
```

**Note:** This process may take some time.

2. CD into 'EmployeeManager' in the terminal:

```js #button { border: none; }
cd EmployeeManager
```

...and then run the following in the terminal and look in the browser:

```js #button { border: none; }
ojet serve
```

After a few moments, you should see this:

<table><tr><td>   
<img src="readmeImages/Screen%20Shot%202018-06-21%20at%2015.37.46.png" alt="alt text" width="400" height="250">
</td></tr></table>

3. Make sure you have a JavaScript editor. Simply using Notepad will not provide the syntax coloring and other JavaScript editor features you need. In your editor, open the sources, explore the structure, and learn about what everything does.

4. Make a change in the 'src/js/views/dashboard.html' file and notice what happens in the browser, without needing to refresh.

### (d) Using the Oracle JET Cookbook

To support your work with Oracle JET, you can **copy and paste** code from the Oracle JET Cookbook.

Go here to explore the Cookbbook: https://www.oracle.com/webfolder/technetwork/jet/jetCookbook.html

For example, take a look at the many data visualizations: https://www.oracle.com/webfolder/technetwork/jet/jetCookbook.html?component=dataVisualizations&demo=gallery

As an example, we are now going to copy and paste the Bar Chart recipe into your application.

1.  Go here: https://www.oracle.com/webfolder/technetwork/jet/jetCookbook.html?component=barChart&demo=default

2.  Click on 'demo.html' and copy the **oj-chart** tag, with all of its content, as shown below...

<table><tr><td>   
<img src="readmeImages/capture_001_24032021_181526.png" alt="alt text" width="500" height="420">
</td></tr></table>

...and paste it into 'src/js/views/dashboard.html', as shown below:

<table><tr><td>   
<img src="readmeImages/capture_002_24032021_182003.png" alt="alt text" width="600" height="357">
</td></tr></table>
   
   3. Click on 'demo.js' and copy the **properties**, as shown below:
   
<table><tr><td>   
<img src="readmeImages/capture_003_24032021_182252.png" alt="alt text" width="500" height="420">
</td></tr></table>

...and paste it into 'src/js/viewmodels/dashboard.js'. Paste it as the first lines after the 'function DashboardViewModel() {', as shown below. Also, include the data provide in the dashboard.js rather than reference it from an external source.

<table><tr><td>   
<img src="readmeImages/capture_004_24032021_182752.png" alt="alt text" width="600" height="436">
</td></tr></table>
   
   4. Add a dependency on 'ojs/ojchart', by adding a reference to 'ojs/ojchart' in the already existing 'define' block in 'src/js/viewmodels/dashboard.js', as shown below:
```js #button { border: none; }   
define(['ojs/ojcore', 'knockout', 'jquery', 'ojs/ojchart'],
```
   
   5. Look in the browser and you should now see a chart, as shown below:
   
<table><tr><td>   
<img src="readmeImages/capture_005_24032021_183108.png" alt="alt text" width="600" height="443">
</td></tr></table>

Now experiment and have some more fun by copying some more Oracle JET components from the Oracle JET Cookbook!

## Part 2: Simple Usage of Oracle JET

In this part, you set up a JSON Server to provide mock data and you set up a grid and form to display and work with the data.

**Tip:** During development, you don't always have access to the backend that provides your data. When you set up the JSON Server, below, you're able to mock your data, which can be very useful during development.

### (a) Provide Mock Data via the JSON Server

In this part, you set up the [JSON Server](https://scotch.io/tutorials/json-server-as-a-fake-rest-api-in-frontend-development) to publish mock data that will be visualized in the Oracle JET application that you'll create via the instructions that follow.

1.  Set up the JSON Server, as follows:

```js #button { border: none; }
npm install -g json-server
```

Details: https://github.com/typicode/json-server

2.  Download and put this file anywhere on disk:

https://raw.githubusercontent.com/geertjanw/ojet-training/master/employeeData.json

**Tip:** Do not put the above file in an Oracle JET application, instead, put it somewhere completely separate, e.g., on your Desktop, and run the command below in the Terminal window from the location of the employeeData.json file.

3.  Run in the Terminal window:

```js #button { border: none; }
json-server --watch employeeData.json
```

4.  Go to http://localhost:3000/employees and see your data via your fake REST endpoint:

<table><tr><td>   
<img src="readmeImages/Screen%20Shot%202018-06-21%20at%2015.15.15.png" alt="alt text" width="400" height="250">
</td></tr></table>

--weganNote deleted note pointing to Oracel APIary resource, as the link returned 404.

### (b) Showing Data in an Oracle JET Grid

1. In the Oracle JET Cookbook, take a look at the ojDataGrid and the CRUD scenarios:

http://www.oracle.com/webfolder/technetwork/jet/jetCookbook.html?component=crud&demo=CRUDGrid

http://www.oracle.com/webfolder/technetwork/jet/jsdocs/oj.ojDataGrid.html

In the above, look at the JS documentation, the description, variations, etc.

2. Here is a simple ojDataGrid, a simplified version of the above references. Copy it below and paste it into the 'src/js/views/dashboard.html' file in your application (make sure you are editing only the files under /src directory) or into one of the other HTML files in 'src/js/views'.

```html #button { border: none; }
<oj-data-grid
  id="datagrid"
  style="height:200px; max-width:477px"
  data="[[dataSource]]"
  selection-mode.row="single"
  dnd.reorder.row="enable"
  header.column.style="width:100px"
>
</oj-data-grid>
```

3. Above, notice that 'dataSource' is referenced, which you need to define in 'src/js/viewmodels/dashboard.js'. Copy/paste the following code for that purpose into 'src/js/viewmodels/dashboard.js' (paste it directly below the 'var self = this' statement) or into one of the other JavaScript files in 'src/js/viewmodels', but make sure you're copying into a file with a name that matches where you copied the HTML in the previosus step:

```js #button { border: none; }
self.url = "http://localhost:3000/employees";

self.collection = new oj.Collection(null, {
  model: new oj.Model.extend({
    idAttribute: "id",
    urlRoot: self.url,
  }),
  url: self.url,
});

self.dataSource = new oj.CollectionDataGridDataSource(self.collection, {
  rowHeader: "id",
  columns: ["FIRST_NAME", "LAST_NAME", "HIRE_DATE", "SALARY"],
});
```

**Note:** In the above, we're making use of constructs that help you to quickly and effectively model and display your underlying data, in particular, [oj.Model](https://docs.oracle.com/cd/E86256_01/jet/reference-jet/oj.Model.html), [oj.Collection](https://docs.oracle.com/cd/E86256_01/jet/reference-jet/oj.Collection.html), and [oj.CollectionDataGridDataSource](https://docs.oracle.com/cd/E86256_01/jet/reference-jet/oj.CollectionDataGridDataSource.html). In turn, these concepts are based on Backbone syntax, e.g., [Backbone 'Collections'](http://backbonejs.org/#Model-Collections).

4. To use the 'ojDataGrid', reference the following at the end of the dependency list passed into the define() call of the 'dashboard.js' file:

```js #button { border: none; }
"ojs/ojdatagrid", "ojs/ojcollectiondatagriddatasource";
```

5. Save your changes. In your application, you should now see this:

<table><tr><td>   
<img src="readmeImages/Screen%20Shot%202018-06-21%20at%2015.50.55.png" alt="alt text" width="400" height="250">
</td></tr></table>

**Tip:** Optionally, for centralized management of your endpoints, create an 'endpoints.json' file in your 'src/js' folder, load it in the dependency list passed into the define() call as 'text!../endpoints.json', reference it as 'endpoints' in the callback function, and then replace hardcoded references to http://localhost:3000/employees with 'JSON.parse(endpoints).employees', assuming the file's content is as follows:

```js #button { border: none; }
{
    "employees": "http://localhost:3000/employees"
}
```

**Note:** Be aware that the order in which the parameters are listed in the dependency list passed into the define() call must match the order in which they are referenced in the callback function, i.e., 'text!../endpoints.json' is 4th in the list in the dependency list passed into the define() call and therefore its reference 'endpoints' must be 4th in the list in the callback function, as shown below:

```js #button { border: none; }
define(['ojs/ojcore', 'knockout', 'jquery', 'text!../endpoints.json',
    'ojs/ojdatagrid', 'ojs/ojcollectiondatagriddatasource'],
        function (oj, ko, $, endpoints) {
```

What does 'text!' mean? That's the protocol defined by https://github.com/requirejs/text, which is part of Oracle JET, used for loading text resources, such as 'endpoints.json'.

In your code, change this line...

```js #button { border: none; }
self.url = "http://localhost:3000/employees";
```

...to this line, so that you're now referencing the endpoints file and parsing it at the same time:

```js #button { border: none; }
self.url = JSON.parse(endpoints).employees;
```

After adding new files, first kill the 'ojet' process in the Terminal window, using Ctrl-C, and then restart it. The 'watch' process, provided by 'ojet', will only look for changes to existing files; it will not build and re-serve new files.

### (c) Displaying the Selected Data in an Oracle JET Form

In this section, you'll add a form that will display the values of the currently selected row, as shown here:

<table><tr><td>   
<img src="readmeImages/Screen%20Shot%202018-06-21%20at%2016.02.46.png" alt="alt text" width="400" height="250">
</td></tr></table>

1. Add properties, using [Knockout observables](http://knockoutjs.com/documentation/observables.html), to the 'dashboard.js' file:

```js #button { border: none; }
var nextKey = 121;
self.inputEmployeeID = ko.observable(nextKey);
self.inputFirstName = ko.observable();
self.inputLastName = ko.observable();
self.inputHireDate = ko.observable();
self.inputSalary = ko.observable();
```

2. Add code for updating the model when there are changes in the view:

```js #button { border: none; }
//build a new model from the observables in the form
self.buildModel = function () {
  return {
    id: self.inputEmployeeID(),
    FIRST_NAME: self.inputFirstName(),
    LAST_NAME: self.inputLastName(),
    HIRE_DATE: self.inputHireDate(),
    SALARY: self.inputSalary(),
  };
};

//used to update the fields based on the selected row:
self.updateFields = function (model) {
  self.inputEmployeeID(model.get("id"));
  self.inputFirstName(model.get("FIRST_NAME"));
  self.inputLastName(model.get("LAST_NAME"));
  self.inputHireDate(model.get("HIRE_DATE"));
  self.inputSalary(model.get("SALARY"));
};
```

3. Create a selection handler that you'll be referencing in the grid:

```js #button { border: none; }
self.handleSelectionChanged = function (event) {
  var selection = event.detail["value"][0];
  if (selection != null) {
    var rowKey = selection["startKey"]["row"];
    self.modelToUpdate = self.collection.get(rowKey);
    self.updateFields(self.modelToUpdate);
  }
};
```

4. Back in 'dashboard.html', add an attribute to the ojDataGrid, to connect selection changes to your handler above:

```html #button { border: none; }
on-selection-changed="[[handleSelectionChanged]]"
```

The ojDataGrid should now look like this:

```html #button { border: none; }
<oj-data-grid
  id="datagrid"
  on-selection-changed="[[handleSelectionChanged]]"
  style="height:200px; max-width:477px"
  data="[[dataSource]]"
  selection-mode.row="single"
  dnd.reorder.row="enable"
  header.column.style="width:100px"
>
</oj-data-grid>
```

5. Display the values of the selected row in the table via the form below, add it below the grid in 'dashboard.html':

```html #button { border: none; }
<oj-form-layout id="form-container" label-edge="top">
  <oj-input-text
    id="firstNameInput"
    label-hint="First Name"
    value="[[inputFirstName]]"
  ></oj-input-text>
  <oj-input-text
    id="lastNameInput"
    label-hint="Last Name"
    value="[[inputLastName]]"
  ></oj-input-text>
  <oj-input-text
    id="inputHireDate"
    label-hint="Date Hired"
    value="[[inputHireDate]]"
  ></oj-input-text>
  <oj-input-text
    id="inputSalary"
    label-hint="Salary"
    value="[[inputSalary]]"
  ></oj-input-text>
</oj-form-layout>
```

6. To use the 'ojInputText' and 'ojDialog', reference the following at the end of the dependency list passed into the define() call of the 'dashboard.js' file:

```js #button { border: none; }
"ojs/ojinputtext", "ojs/ojformlayout";
```

7. In your application, you should now see this, i.e., when a row is selected its values should be visible in the form:

<table><tr><td>   
<img src="readmeImages/Screen%20Shot%202018-06-21%20at%2016.02.46.png" alt="alt text" width="400" height="250">
</td></tr></table>

   
## Checkpoint Before Part 3
[ZIP with src of project to date. Run ojet restore and ojet serve after downloading and extracting it.](https://github.com/wegan/sandboxjet/blob/main/EmployeeManager-Parts-001-002.zip)