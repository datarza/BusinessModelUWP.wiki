With the classical approach the UWP application encapsulates visualization logic and business logic in the same place, as well as SQL queries or queries to the services. Developer has to create a page and code that is serving this page (code-behind). This approach is perfect for implementing the simple requirements and the simple business logic.

Let's implement the UWP page with code-behind that extracts departments and related employees from [database model](/CanadianBeaver/BusinessModelUWP/wiki/Simple-Model-for-examples) and visualizes these rows. 

The XAML of Page:
```HTML
<Page x:Class="ExamplesWithoutBusinessModels.DefaultPage"
  xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
  xmlns:d="http://schemas.microsoft.com/expression/blend/2008"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006">

  <ListView x:Name="departmentsListView">
    <ListView.ItemTemplate>
      <DataTemplate>
        <StackPanel Orientation="Vertical">
          <StackPanel Orientation="Horizontal">
            <TextBlock Text="{Binding DisplayName}"/>
          </StackPanel>
          <StackPanel Orientation="Horizontal">
            <TextBlock>Male employees:</TextBlock>
            <TextBlock Text="{Binding MaleEmployees}"/>
          </StackPanel>
          <StackPanel Orientation="Horizontal">
            <TextBlock>Female employees:</TextBlock>
            <TextBlock Text="{Binding FemaleEmployees}"/>
          </StackPanel>
        </StackPanel>
      </DataTemplate>
    </ListView.ItemTemplate>
  </ListView>
</Page>
```
The code-behind of Page:
```cs
using System.Linq;
using Database;
using Database.Models;
using Windows.UI.Xaml.Navigation;

namespace ExamplesWithoutBusinessModels
{
  public sealed partial class DefaultPage
  {
    public DefaultPage()
    {
      this.InitializeComponent();
    }

    protected override void OnNavigatedTo(NavigationEventArgs e)
    {
      base.OnNavigatedTo(e);
      using (var db = new DatabaseContext())
      {
        this.departmentsListView.ItemsSource = db.Departments
          .OrderByDescending(d => d.Employees.Count())
          .Take(5)
          .Select(d => new
          {
            Id = d.Id,
            DisplayName = d.Name,
            FemaleEmployees = d.Employees.Count(em => em.Gender == DBConstants.Gender_Female),
            MaleEmployees = d.Employees.Count(em => em.Gender == DBConstants.Gender_Male),
          })
          .ToArray();
      }
    }
  }
}
```
The key features are:
* In XAML code of the page should be defined controls that will be used for data visualization
* In code-behind of the page should be realized logic for extracting data and binding this data to the properties of controls by name

As an alternative, in code-behind can be defined properties for keeping extracted data. These properties can be bind in XAML via `{x:Bind}` markup extension.
