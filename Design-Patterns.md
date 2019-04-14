### N-Layer Design
The RESTful Express app that makes up the backend for *Proverb* closely follows N-Layer architecture. Controllers make up the presentation layer, manager classes contain business logic, and data actions are handled by the Database class. An example snipit is provided under the [RESTful API with Express](Technologies-and-Tools#restful-api-with-express) section of [Technologies and Tools](Technologies-and-Tools). The first version of the architecture looked like this:  

[![Basic server architecture diagram.](img/server-architecture.png)](https://raw.githubusercontent.com/wiki/ConnorJamesLow/Showcase/img/server-architecture.png)
*Basic server architecture*

[*Top*](#)  

### DTO 
To provide predictable responses from the REST Api, *Proverb* uses DTO objects generated from a custom builder class. Here is a simplified version:
```js
class DTO {
  constructor() {
    this.status = settings.response.DEFAULT.code;
    this.message = settings.response.DEFAULT.message;
    this.data = [];
  }

  /**
   * Set the response status code.
   * @param {number} status The response status code.
   */
  setStatus(status) {
    this.status = status;
  }

  /**
   * Set the response message.
   * @param {string} message The response message.
   */
  setMessage(message) {
    this.message = message;
  }

  /**
   * Append an item to the response data array.
   * @param {*} data An item to add to the response data.
   */
  addToDataArray(data) {
    this.data.push(data);
  }

  /**
   * Get the resulting response DTO and reset the builder state to defaults.
   * @returns The DTO.
   */
  build() {
    // create the response
    const response = {
      status: this.status,
      message: this.message,
      data: this.data
    };
    // reset defaults.
    this.status = settings.response.DEFAULT.code;
    this.message = settings.response.DEFAULT.message;
    this.data = [];
    this._isSingleValue = false;
    // return response
    return response;
  }
}
```  

[*Top*](#)  

### DAO
I used a DAO to encapsulate my persistence logic and technologies. This allowed me to create a simplified API to work with the rest of my Express application. The following sub-section of the prior server architecture diagram demonstrates how the mongoose library was entirely implemented in the DAO, including document schemas:  

![DAO architecture](img/dao-architecture.png)
*DAO structure*
  
[*Top*](#)  
