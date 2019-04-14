*Proverb* is built on a variation of the MEAN stack: **MongoDB**, **Express**, **React**, and **Node**.  

### RESTful API with Express
I used **Postman** to test my Express API and add initial data. Postman provides tools to create collections of requests and test scripts.
![Api Collection Runner](img/api_test_suite.gif)  
*Running a Postman Test suite to test a collection of API routes all at once.*

The structure of the Express backend imitates layered architecture for a loosely coupled design: my Express app routes requests to controller methods, which pass a callback through a business layer to my data layer, where the results of the asynchronous database query can be sent to the client. Here is an example process used to get a resource by its id:
> Server script
```js 
const app = mainController.setup();

app.post('/api/resource/', resourceController.createResource);
app.get('/api/resource/:id', resourceController.getResource);
app.put('/api/resource/:id', resourceController.updateResource);
app.get('/api/resource', resourceController.searchResources);
```
> Resource Controller
```js
  getResource(req, res) {
    const id = DataParser.getParamByName(req, 'id');

    // on success callback: send the data.
    const success = (result) => {
      dto.setSingleValueData(result);
      return res.send(dto.build());
    };

    // callback for fail (could not find a resource with the given id)
    const fail = () => {
      dto.setSingleValueData('Could not find a resource with that id!');
      dto.setDetails(settings.response.NOT_FOUND);
      return res.send(dto.build());
    };
    return manager.getById(id, success, fail);
  }
```
> Resource Manager
```js
  getById(id, success, fail) {
    const handler = (err, data) => {
      if (err) {
        fail(err);
      } else {
        success(data);
      }
    };

    // The DAO will execute the query and pass the data to the 
    // callback functions defined in the Controller.
    return this.db.findById(this.model, id, handler);
  }
```
The documentation for my Express API is available on [Swagger](https://app.swaggerhub.com/apis-docs/ConnorJamesLow/Proverb/).

[*Top*](#)  

### Mongo Database
In order to improve consistency of data structures, *Proverb* utilizes **Mongoose.js**. This adds some abstractions and utilities for accessing and modifying data. Schemas are used to define the strucutre of documents within a collection. Here is an example schema, used for the resource collection:
```js
const resource = new mongoose.Schema({
  name: {
    type: String,
    required: true
  },
  contentType: {
    type: String,
    default: 'Other'
  },
  topics: [String],
  content: {},
  meta: {
    author: String,
    datePublished: {
      type: String,
      default: Date.now
    },
    dateAdded: {
      type: String,
      default: Date.now
    },
  }
});
```

[*Top*](#)  

### React
*Proverb* has an appealing and practical design thanks to the Material-UI library for React. I used Material-UI to build versitle components that can be reused throughout *Proverb*. These provide a consistent design, reduce code size, and eliminate redundant work. For example, **FormContent** is used everywhere the application has forms:
```jsx
export default class FormContent extends Component {
  static propTypes = {
    schema: PropTypes.arrayOf(PropTypes.shape({})).isRequired, // defines the inputs
    onSubmit: PropTypes.func.isRequired, // submission handler
    initialData: PropTypes.shape({}).isRequired, // the initial input values
    disabled: PropTypes.bool // global form field disable
  }

  static defaultProps = {
    disabled: true
  }

  constructor(props) {
    super(props);
    const { initialData } = this.props;
    this.state = initialData;
    this.handleChange = this.handleChange.bind(this);
  }

  componentDidMount() { }

  /**
   * Generate the form fields using the schema prop.
   */
  getInputs() {
    const { schema } = this.props;
    return Util.generateInputs(schema, this.handleChange, this.state);
  }

  /**
   * Updates the state form referencing the onChange event.
   *
   * @param {Event} event The change event from the form element.
   */
  handleChange(event) {
    const { name, value } = event.target;
    // dynamically link all inputs through dictionary reference using the element's name.
    // this will update the displayed value on the DOM.
    this.setState({
      [name]: value
    });
  }

  render() {
    const { onSubmit, disabled } = this.props;
    return (
      <Grid container alignContent="center" justify="center">
        <Grid item xs={11} container spacing={8}>
          {this.getInputs()}
          <Grid item xs={12}>
            <Button
              classes={styles.Button}
              onClick={() => onSubmit(this.state)}
              disabled={disabled}
            >
              Submit
            </Button>
          </Grid>
        </Grid>
      </Grid>
    );
  }
}
```

I used a number of tools when developing the React application. For debugging and experimentation, I used the React Developer Tools for Chrome, which provides an interface for manual prop and state manipulation. I used Webpack dev-server to automate re-building of components during development, boosting productivity. Finally, I used a modified ES Lint rule set extended from Air BnB to enforce common syntax.

![Developer Tools](img/developer-tools.gif)
*React Developer Tools*

[*Top*](#)  