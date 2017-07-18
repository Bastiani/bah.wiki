## For use any component, theme provider is required.
```JSX
import { ThemeProvider, injectGlobal } from 'styled-components';
import theme from '@rafacdb/bah/src/node_modules/theme';
```
Example of usage:
```JSX
import React, { Component } from 'react';
import { ThemeProvider, injectGlobal } from 'styled-components';
import { Link, Route } from 'react-router-dom';
import 'font-awesome/css/font-awesome.min.css';
import theme from '@rafacdb/bah/src/node_modules/theme';
import { LayoutAdmin, Header, Nav, Article, Footer, Sidebar, SidebarItem } from '@rafacdb/bah';

import Page from '../page/page';
import Dashboard from '../dashboard/dashboard';

class Admin extends Component {
  render() {
    // eslint-disable-next-line
    injectGlobal`
      * {
        margin: 0;
        padding: 0;
      }
      html,
      body {
        width: 100%;
        height: 100%;
        font-family: ${theme.bahFontFamily};
        color: ${theme.bahDefaultTextColor};
        background-color: ${theme.bahDefaultBackgroundColor};
      }
    `;
    return (
      <div>
        <ThemeProvider theme={theme}>
          <div>
            <Header>header</Header>
            <LayoutAdmin>
              <Article>
                {this.props.children}
                <Route path="/page" component={Page} />
                <Route path="/dashboard" component={Dashboard} />
              </Article>
              <Nav>
                <Sidebar>
                  <SidebarItem>
                    <input type="checkbox" id="menu1" />
                    <label htmlFor="menu1">Principal</label>
                    <ul>
                      <li>
                        <Link to="/">
                          <i className={'fa fa-home'} /> Home
                        </Link>
                      </li>
                      <li>
                        <Link to="/dashboard">Dashboard</Link>
                      </li>
                      <li>
                        <Link to="/page">Páginas</Link>
                      </li>
                    </ul>
                  </SidebarItem>
                </Sidebar>
              </Nav>
            </LayoutAdmin>
            <Footer>Footer</Footer>
          </div>
        </ThemeProvider>
      </div>
    );
  }
}

export default Admin;
```

### List of components
* [LayoutAdmin](https://github.com/Bastiani/bah/wiki/LayoutAdmin)
    * Header
    * Nav
    * Article
    * Footer
    * Aside
    * Sidebar
    * SidebarItem
* [Checkbox](https://github.com/Bastiani/bah/wiki/Radio-and-Checkbox)
* [Radio](https://github.com/Bastiani/bah/wiki/Radio-and-Checkbox)
* [Buttons](https://github.com/Bastiani/bah/wiki/Buttons)
* [Input](https://github.com/Bastiani/bah/wiki/Form,-FormFields,-Input,-InputRedux)
* [InputRedux](https://github.com/Bastiani/bah/wiki/Form,-FormFields,-Input,-InputRedux)
* [Form](https://github.com/Bastiani/bah/wiki/Form,-FormFields,-Input,-InputRedux)
* [FormFields](https://github.com/Bastiani/bah/wiki/Form,-FormFields,-Input,-InputRedux)
* [Tab](https://github.com/Bastiani/bah/wiki/Tabs)
* [Table](https://github.com/Bastiani/bah/wiki/Table)
* [TableHeader](https://github.com/Bastiani/bah/wiki/Table)
* [TableRow](https://github.com/Bastiani/bah/wiki/Table)
* [TableCol](https://github.com/Bastiani/bah/wiki/Table)
* [Paginate](https://github.com/Bastiani/bah/wiki/Paginate)
