# example.html
```
<!-- EXAMPLE TEMPLATE -->
<tr>
  <td width="[m_width]" bgcolor='[bgcolor]'>
      [text]
  </td>
</tr>

```

# default.json
```
{
  "name": "Example",
  "metadata": {
    "type": "images"
  },    
  "content": [
    {
      "title": "background color",
      "key": "bgcolor",
      "value": "#f2f2f2",
      "type": "inputcolor"
    },
    {
      "title": "text",
      "key": "text",
      "value": "Lorem ipsum",
      "type": "textarea"
    }
  ]
}
```