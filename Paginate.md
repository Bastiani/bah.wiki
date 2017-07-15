### Paginate
![Paginate](http://i.imgur.com/2tR0IGk.gif)
```JSX
<Paginate count={this.props.count} perPage={2} func={this.props.getList} />
```
* _**count**_: total registers
* _**perPage**_: registers per page
* _**func**_: receive function with two parameters (limit, skip)

**Function example:**
```JSX
export function getList(limit, skip, field, value) {
  let params = '';
  if (field && value) {
    params += `&${field}=${value}`;
  }
  if (limit && skip !== 0) {
    params += `&limit=${limit}&skip=${skip}`;
  } else if (limit) {
    params += `&limit=${limit}`;
  }

  const request = axios.get(`${BASE_URL}/pages/?sort=_id${params}`);
  return {
    type: 'PAGES_FETCHED',
    payload: request,
  };
}
```