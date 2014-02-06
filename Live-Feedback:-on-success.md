**success** is an optional property of the validation type object.

assign a function with the following signature:
```javascript
function(value, validationAttributeValue, $element, model, ngModelController, $scope){
 //TODO: perform your on success action here
}

        {
            customValidationAttribute: 'validationConfirmPassword',
            success: function(value, validationAttributeValue, $element, model, ngModelController, $scope){
                 $element.addClass('PasswordSuccessCls');
            },
            errorMessage: 'Passwords do not match.',
            validator: function (errorMessageElement, val, attr, element, model, modelCtrl) {
                return model.password.trimRight() === element.val().trimRight();
            }
         }
```