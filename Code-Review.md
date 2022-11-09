# Procedure


<table>
  <tr>
   <td><strong>Purpose</strong>
   </td>
   <td>
<ul>

<li>To check that the code is working correctly

<li>To check that code not redundant

<li>To improve code coverage
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>Preconditions</strong>
   </td>
   <td>
<ul>

<li>Completed and reviewed program

<li>Code review checklist

<li>Everyone in group understand the code
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Steps</strong>
   </td>
   <td><strong>Activities</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td><strong>1</strong>
   </td>
   <td><strong>Preparation</strong>
   </td>
   <td>
<ul>

<li>Team members discuss the agenda of the meeting, and the current condition of the work product.
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>2</strong>
   </td>
   <td><strong>Review</strong>
   </td>
   <td>
<ul>

<li>Each team member discusses the issues they encountered during the code review. 
    The author either agrees or rejects the position. If the author doesn't agree, they must explain the reason, otherwise  the problem will be resolved in the rework process.
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>3</strong>
   </td>
   <td><strong>Correct & Rework</strong>
   </td>
   <td>
<ul>

<li>Each team member will comment on suggested solutions for the problem.
</li>
</ul>
   </td>
  </tr>
  <tr>
   <td><strong>4.</strong>
   </td>
   <td><strong>Follow-up</strong>
   </td>
   <td>
<ul>

<li>Group members will check that the solutions are acceptable.

<li>All identified issues by fix & rework will be more reviewed.
</li>
</ul>
   </td>
  </tr>
</table>



<table>
  <tr>
   <td><strong>Postconditions</strong>
   </td>
   <td>
<ul>

<li>complete review of the code

<li>Every bugs in the code has resolve

<li>Review of code review checklists
</li>
</ul>
   </td>
  </tr>
</table>


# Code Checklist

* Code format


    [ ] Naming convention ( camel case )


    [ ] Docstring


    [ ] Indentation ( follow PEP8 by pylint )

* Test quality

    [ ] code coverage above 80%

    [ ] URL link correctly

    [ ] All url links to the right page?
                             
* Class and Function

    [ ] Error and exception handling

* Security

    [ ] User authentication

    [ ] Externalize configuration

# Summary
This code review is used for detecting bugs, checking redundant code ,and code format for more readability and understanding.

# Issues
* [ ] [Issues#67](https://github.com/WePays/WePay/issues/67) Payment status doesn't update.
* [ ] [Issues#68](https://github.com/WePays/WePay/issues/68) Headers can pay him/herself.
* [ ] [Issues#69](https://github.com/WePays/WePay/issues/69) When the bill is not created(initial) the bill appears on the bill page.
* [ ] [Issues#70](https://github.com/WePays/WePay/issues/70) When randomly type url it will be 404 error instead of redirect to bill page.
