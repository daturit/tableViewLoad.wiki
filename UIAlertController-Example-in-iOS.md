### 1) CREATE A SIMPLE ALERT DIALOG

Using the below code you can create UIAlertController with style **UIAlertControllerStyleAlert**  and present it.

    UIAlertController * alert =   [UIAlertController
                                    alertControllerWithTitle:@"My Title"
                                    message:@"Enter User Credentials"
                                    preferredStyle:UIAlertControllerStyleAlert];
     
        [self presentViewController:alert animated:YES completion:nil];
    
###   2) CREATE AN ALERT DIALOG WITH ACTIONS
  Below is the UIAlertController Example with acctions:

    UIAlertController * alert =   [UIAlertController
                                 alertControllerWithTitle:@"Info"
                                 message:@"You are using UIAlertController"
                                 preferredStyle:UIAlertControllerStyleAlert];
    
       UIAlertAction* ok = [UIAlertAction
                        actionWithTitle:@"OK"
                        style:UIAlertActionStyleDefault
                        handler:^(UIAlertAction * action)
                        {
                                [alert dismissViewControllerAnimated:YES completion:nil];
                             
                        }];
       UIAlertAction* cancel = [UIAlertAction
                            actionWithTitle:@"Cancel"
                           style:UIAlertActionStyleDefault
                           handler:^(UIAlertAction * action)
                           {
                               [alert dismissViewControllerAnimated:YES completion:nil];
                                                       
                           }];
    
       [alert addAction:ok];
       [alert addAction:cancel];
    
       [self presentViewController:alert animated:YES completion:nil];
   
###    3) CREATE AN ACTION SHEET WITH ACTIONS

       UIAlertController * view =   [UIAlertController
                                 alertControllerWithTitle:@"My Title"
                                 message:@"Select you Choice"
                                 preferredStyle:UIAlertControllerStyleActionSheet];
    
       UIAlertAction* ok = [UIAlertAction
                        actionWithTitle:@"OK"
                        style:UIAlertActionStyleDefault
                        handler:^(UIAlertAction * action)
                        {
                            //Do some thing here
                            [view dismissViewControllerAnimated:YES completion:nil];
                             
                        }];
       UIAlertAction* cancel = [UIAlertAction
                            actionWithTitle:@"Cancel"
                            style:UIAlertActionStyleDefault
                            handler:^(UIAlertAction * action)
                            {
                                [view dismissViewControllerAnimated:YES completion:nil];
                                 
                            }];
    
    
       [view addAction:ok];
       [view addAction:cancel];
       [self presentViewController:view animated:YES completion:nil];
   
### 4) CREATE AN ALERT DIALOG WITH USERNAME AND PASSWORD FIELDS.

       UIAlertController * alert =   [UIAlertController
                                  alertControllerWithTitle:@"My Title"
                                  message:@"Enter User Credentials"
                                  preferredStyle:UIAlertControllerStyleAlert];
     
        UIAlertAction* ok = [UIAlertAction actionWithTitle:@"OK" style:UIAlertActionStyleDefault
                                               handler:^(UIAlertAction * action) {
                                                   //Do Some action here
                                                    
                                               }];
        UIAlertAction* cancel = [UIAlertAction actionWithTitle:@"Cancel" style:UIAlertActionStyleDefault
                                                   handler:^(UIAlertAction * action) {
                                                       [alert dismissViewControllerAnimated:YES completion:nil];
                                                   }];
     
        [alert addAction:ok];
        [alert addAction:cancel];
     
        [alert addTextFieldWithConfigurationHandler:^(UITextField *textField) {
            textField.placeholder = @"Username";
        }];
        [alert addTextFieldWithConfigurationHandler:^(UITextField *textField) {
            textField.placeholder = @"Password";
            textField.secureTextEntry = YES;
        }];
     
        [self presentViewController:alert animated:YES completion:nil];
    
   