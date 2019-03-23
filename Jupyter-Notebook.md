# Custom Jupyter toolbar

```JS
// file my_extension/main.js

define(['base/js/namespace'], function(Jupyter) {
    
    function load_ipython_extension() {

        var handler = function () {
            
            alert('Start run Jupyter macro...');
            
            for (let i=0; i<10; i++) {
                Jupyter.notebook.insert_cell_at_bottom();
                let last_cell = Jupyter.notebook.get_cell(-1);
                last_cell.set_text('print("Test")\nprint("Test")');
                last_cell.execute();
            }
            
        };

        var action = {
            icon       : 'fa-bolt',
            help       : 'Run Jupyter macro',
            help_index : 'zz',
            handler    : handler
        };
        var prefix = 'my_extension';
        var action_name = 'show-alert';

        var full_action_name = Jupyter.actions.register(action, action_name, prefix);
        Jupyter.toolbar.add_buttons_group([full_action_name]);
    }

    return {
        load_ipython_extension: load_ipython_extension
    };
    
});
```

```bash
jupyter nbextension install ./XXX/jupyter_ext/my_extension/
jupyter nbextension enable my_extension/main --sys-prefix
```