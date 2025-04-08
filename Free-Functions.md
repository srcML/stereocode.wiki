A ```free function``` is a function that is not bound to a particular class. Static methods/functions as well as friend functions (C++) are also considered as free functions. 

<table>
  <thead>
    <tr>
      <th style="text-align: center;">Type</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: center;">predicate</td>
      <td>Returns a bool derived from the parameters</td>
    </tr>
    <tr>
      <td style="text-align: center;">property</td>
      <td>Returns a non-bool derived from the parameters</td>
    </tr>
    <tr>
      <td style="text-align: center;">global-command</td>
      <td>Modifies a global or a static variable</td>
    </tr>
    <tr>
      <td style="text-align: center;">command</td>
      <td>Modifies a parameter passed by reference</td>
    </tr>
    <tr>
      <td style="text-align: center;">factory</td>
      <td>Creates and returns a new locally created object</td>
    </tr>
    <tr>
      <td style="text-align: center;">main</td>
      <td>A main function</td>
    </tr>
    <tr>
      <td style="text-align: center;">literal</td>
      <td>Does not read or change parameters. No calls to other class methods or to 
free functions </td>
    </tr>
    <tr>
      <td style="text-align: center;">wrapper</td>
      <td>Does not read or change parameters. Has at least one call to other class 
methods or to a free function</td>
    </tr>
    <tr>
      <td style="text-align: center;">empty</td>
      <td>Has no statements.</td>
    </tr>
  </tbody>
</table>

TABLE 1. Taxonomy of Free Function Stereotypes.