---
Changing your form syntax in controller after you nest resources:
http://railscasts.com/episodes/139-nested-resources

```
resources :users
  resources :closets do
    resources :garments, shallow: true
  end
end
```
Thanks J!
---