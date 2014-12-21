To ensure that confirm password works make sure you specify the id of the password field as the value of **passwordFieldId** attribute of the input field for confirm password.

Here is a [live example in a plunker](http://plnkr.co/edit/cJToWi?p=preview)

Usage Example:


     <label for="password">Password</label>
     <input type="text" id="password" name="pwd" ng-model="user.password"/>


    <label for="confirmPassword">Confirm Password</label>
    <input type="text" id="confirmPassword" name="confirmPassword" passwordFieldId="password" 
       ng-model="user.confirmPassword" 
       validation-confirm-password="true" 
       validation-field-required="true"
    />


