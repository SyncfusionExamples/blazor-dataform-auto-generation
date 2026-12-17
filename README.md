# Blazor DataForm Auto-generation

## Project Overview
This sample demonstrates how to use the Syncfusion [Blazor Data Form](https://www.syncfusion.com/blazor-components/blazor-data-form) component to automatically generate form fields from a data model. The application configures an employee model and displays editors for the model properties in a two-column Data Form layout.

## Features
- Uses the Syncfusion Blazor `SfDataForm` component to display a form based on an employee model.
- Uses `FormAutoGenerateItems` to generate form fields automatically from the model properties.
- Defines an `Employee` model with employee ID, name, email, date of birth, and date of joining properties.
- Configures a two-column Data Form layout with column spacing and a fixed width.
- Uses `DataAnnotationsValidator` for form validation.
- Applies DataAnnotations attributes for required fields, email validation, display names, placeholders, and editable fields.
- Applies Data Form display options for column span and date range configuration.

## Prerequisites
Ensure the following requirements are met before running this project:
- [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/), or [Visual Studio Code](https://code.visualstudio.com/) with the C# Dev Kit extension

## Installation

### Clone the Repository
Clone the repository and navigate to the project directory:
```bash
git clone https://github.com/SyncfusionExamples/blazor-dataform-auto-generation.git
```
### Run the Application
**Visual Studio 2026**

1. Open the cloned repository folder.
2. Open the solution file:

   `Blazor_Auto_Generated_Data_Form.sln`

3. Restore the NuGet packages by rebuilding the solution.
4. Set the startup project to:

   `Blazor_Auto_Generated_Data_Form`

5. Build the solution.
6. Run the application using `Ctrl+F5`.
7. Open the application URL displayed by Visual Studio after launch.
8. Verify that the employee fields are displayed in the auto-generated Blazor Data Form.

**Visual Studio Code**

1. Open the cloned repository folder in Visual Studio Code.
2. Open the integrated terminal.
3. Navigate to the project directory:

```bash
cd blazor-dataform-auto-generation
```

4. Restore the NuGet packages:

```bash
dotnet restore
```

5. Run the project:

```bash
dotnet run
```

6. Open the local URL displayed in the terminal after the application starts.
7. Verify that the employee fields are displayed in the auto-generated Blazor Data Form.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- Official documentation: [Blazor Data Form auto generation documentation](https://blazor.syncfusion.com/documentation/data-form/autogeneration)

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
