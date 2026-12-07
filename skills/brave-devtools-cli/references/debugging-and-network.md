# Debugging & Network Reference

Detailed flags and advanced commands for network inspection, mocking, console messages, CSS inspection, logpoints, Lighthouse audits, screencasts, and additional input/navigation commands.

## Network Inspection & Mocking

```bash
brave-devtools get_network_request 1 # Get the currently selected network request for page 1
brave-devtools get_network_request 1 --reqid 1 --requestFilePath "req.md" # Get request by id and save to file
brave-devtools get_network_request 1 --reqid 1 --responseFilePath "res.md" # Save response body to file
brave-devtools list_network_requests 1 # List all network requests for page 1
brave-devtools list_network_requests 1 --pageSize 50 --pageIdx 0 # List network requests with pagination
brave-devtools list_network_requests 1 --resourceTypes fetch # Filter requests by resource type
brave-devtools list_network_requests 1 --includePreservedRequests true # Include preserved requests
brave-devtools mock_network 1 --route 'https://example.com/app.js*' \
  --body /tmp/app.js # Replace a response with a local file
brave-devtools mock_network 1 --route 'https://example.com/app.js*' \
  --upstream https://example.com/dev.js # Use an upstream URL instead
brave-devtools mock_network 1 # Inspect all mocks
brave-devtools mock_network 1 --resourceType script # Inspect script mocks
brave-devtools remove_network_mock 1 --route 'https://example.com/app.js*'
brave-devtools remove_network_mock 1 # Clear all mocks for page 1
```

## Debugging, Audits & Recording

```bash
brave-devtools evaluate_script "() => document.title" --pageId 1 # Evaluate a JavaScript function on page 1
brave-devtools evaluate_script "(a) => a.innerText" --pageId 1 --args 1_4 # Evaluate JS with UID arguments on page 1
brave-devtools evaluate_script --pageId 1 --sourcePath /path/to/script.js --format script # Evaluate a local classic JavaScript file on page 1
brave-devtools get_console_message 1 1 # Gets a console message by its ID
brave-devtools get_css_styles 1 "1_4" # Get CSS styles with pagination on page 1 (default: 10 rules, pageIdx 0)
brave-devtools get_css_styles 1 "1_4" --pageSize 20 --pageIdx 1 # Paginate CSS rules with custom page size and custom 0-based page index
brave-devtools lighthouse_audit 1 --mode "navigation" # Run Lighthouse audit for navigation
brave-devtools lighthouse_audit 1 --mode "snapshot" --device "mobile" # Run Lighthouse audit for a snapshot on mobile
brave-devtools lighthouse_audit 1 --outputDirPath ./out # Run Lighthouse audit and save reports
brave-devtools list_console_messages 1 # List all console messages
brave-devtools list_console_messages 1 --pageSize 20 --pageIdx 1 # List console messages with pagination
brave-devtools list_console_messages 1 --types error --types info # Filter console messages by type
brave-devtools list_console_messages 1 --includePreservedMessages true # Include preserved messages
brave-devtools set_logpoints 1 "src/app.ts:42 'total', cart.total" # Set logpoints on page 1
brave-devtools set_logpoints 1 # Remove all logpoints on page 1
brave-devtools take_screenshot 1 # Take a screenshot of the page viewport
brave-devtools take_screenshot 1 --fullPage true --format "jpeg" --quality 80 # Take a full page screenshot as JPEG with quality
brave-devtools take_screenshot 1 --uid "id" --filePath "s.png" # Take a screenshot of an element
brave-devtools take_snapshot 1 # Take a text snapshot of the page from the a11y tree
brave-devtools take_snapshot 1 --verbose true --filePath "s.txt" # Take a verbose snapshot and save to file
brave-devtools screencast_start 1 --filePath "screen.mp4" # Starts an mp4 screencast recording on page 1
brave-devtools screencast_stop 1 # Stops the active screencast on page 1
```

## Additional Input & Navigation Options

```bash
brave-devtools hover 1 "id" # Hover over an element (--includeSnapshot true)
brave-devtools drag 1 "src" "dst" # Drag an element onto another element (--includeSnapshot true)
brave-devtools handle_dialog 1 accept # Handle a browser dialog (accept/dismiss --promptText "hi")
brave-devtools upload_file 1 "id" "file.txt" # Upload a file through an element (--includeSnapshot true)
brave-devtools navigate_page 1 --type "reload" --ignoreCache true # Reload page ignoring cache
brave-devtools navigate_page 1 --url "https://example.com" --timeout 5000 # Navigate with a timeout
brave-devtools navigate_page 1 --type "reload" --handleBeforeUnload "accept" # Handle before unload dialog
brave-devtools navigate_page 1 --type "back" --initScript "foo()" # Navigate back and run an init script
brave-devtools new_page "https://example.com" --background true --timeout 5000 # Create new page in background
brave-devtools new_page "https://example.com" --isolatedContext "ctx" # Create new page with isolated context
brave-devtools select_page 1 --bringToFront true # Select a page and bring it to front
```
