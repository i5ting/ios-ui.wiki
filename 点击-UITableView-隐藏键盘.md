在 UITableView 上加手势

```
UITapGestureRecognizer *gestureRecognizer = [[UITapGestureRecognizer alloc] initWithTarget:self action:@selector(hideKeyboard)];
[self.tableView addGestureRecognizer:gestureRecognizer];
```


ps:加上这句不会影响你 tableview 上的 action (button,cell selected...)

```
gestureRecognizer.cancelsTouchesInView = NO;
```

原帖地址: http://stackoverflow.com/questions/2321038/dismiss-keyboard-by-touching-background-of-uitableview


so 在base tableview上加上


```
    
    [self.tableView setBackgroundColor:[UIColor colorWithHexString:@"f5f5f5"]];
    
    //    self.tableView.frame = CGRectMake(0, SCREEN_HEIGHT - 144, SCREEN_WIDTH, 44);
    
    //    self.tableView.contentSize = CGSizeMake(SCREEN_WIDTH, SCREEN_HEIGHT-111);
    //    self.tableView.backgroundColor = [UIColor redColor];
    
    self.view.backgroundColor = [UIColor blackColor];
    //    self.view.frame = CGRectMake(0, SCREEN_HEIGHT - 144, SCREEN_WIDTH, 44);
    UITapGestureRecognizer *gestureRecognizer = [[UITapGestureRecognizer alloc] initWithTarget:self action:@selector(hideKeyboard)];
    gestureRecognizer.cancelsTouchesInView = NO;
    [self.tableView addGestureRecognizer:gestureRecognizer];
}

- (void) hideKeyboard {
    [[UIApplication sharedApplication] sendAction:@selector(resignFirstResponder) to:nil from:nil forEvent:nil];
}
```