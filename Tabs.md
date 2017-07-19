### Tabs
![Tabs](http://i.imgur.com/b5nYuz2.gif)
```JSX
const tabs = [
  {
    id: 'lista',
    tabCaption: 'Lista de Páginas',
    active: true,
    visible: true,
    get content() {
      return 'content';
    },
  },
  {
    id: 'incluir',
    tabCaption: 'Incluir',
    visible: true,
    get content() {
      return 'content';
    },
  },
  {
    id: 'editar',
    tabCaption: 'Editar',
    visible: true,
    get content() {
      return 'content';
    },
  },
];

<Tab tabs={tabs} />
```
**Integrated with Redux**
```JSX
import { selectTab, showTabs } from '@rafacdb/bah/lib/tabActions';
```
_**Actions**_:
```JSX
showTabs('lista', 'incluir', 'editar')
selectTab('lista')
```
**Reducers:**
```JSX
import { combineReducers } from 'redux';

import TabReducer from '@rafacdb/bah/lib/tabReducer';

const rootReducer = combineReducers({
  tab: TabReducer,
});
```