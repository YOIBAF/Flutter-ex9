import 'package:flutter/material.dart';
import 'firestore_update.dart';
import 'firestore_search.dart';

class UpdateOperationPage extends StatefulWidget {
  const UpdateOperationPage({super.key});

  @override
  State<UpdateOperationPage> createState() => _UpdateOperationPageState();
}

class _UpdateOperationPageState extends State<UpdateOperationPage> {
  final FirestoreUpdate _firestoreUpdate = FirestoreUpdate();
  final FirestoreSearch _firestoreSearch = FirestoreSearch();
  final TextEditingController _searchController = TextEditingController();
  final TextEditingController _editController = TextEditingController();
  List<Map<String, dynamic>> _items = [];
  List<Map<String, dynamic>> _filteredItems = [];
  bool _isSearching = false;
  String? _editingId;
  String _result = '';

  @override
  void initState() {
    super.initState();
    _loadItems();
    _searchController.addListener(_onSearchChanged);
  }

  @override
  void dispose() {
    _searchController.dispose();
    _editController.dispose();
    super.dispose();
  }

  void _onSearchChanged() {
    setState(() {
      _isSearching = _searchController.text.isNotEmpty;
      if (_isSearching) {
        _filteredItems = _items.where((item) =>
          item['name'].toString().toLowerCase().contains(_searchController.text.toLowerCase())
        ).toList();
      }
    });
  }

  Future<void> _loadItems() async {
    try {
      final querySnapshot = await _firestoreSearch.getAllDocuments('packing_items');
      if (mounted) {
        setState(() {
          _items = querySnapshot.docs.map((doc) => {'id': doc.id, ...doc.data() as Map<String, dynamic>}).toList();
          _result = 'Loaded ${_items.length} items for editing';
        });
      }
    } catch (e) {
      setState(() {
        _result = 'Error loading items: $e';
        _items = [];
      });
    }
  }

  Future<void> _startEditing(String docId, String currentName) async {
    setState(() {
      _editingId = docId;
      _editController.text = currentName;
    });
  }

  Future<void> _saveEdit() async {
    if (_editingId != null && _editController.text.isNotEmpty) {
      try {
        await _firestoreUpdate.updateField('packing_items', _editingId!, 'name', _editController.text);
        setState(() {
          _editingId = null;
          _editController.clear();
          _result = 'Item updated successfully!';
        });
        if (mounted) _loadItems();
      } catch (e) {
        setState(() {
          _result = 'Error updating item: $e';
        });
      }
    }
  }

  Future<void> _cancelEdit() async {
    setState(() {
      _editingId = null;
      _editController.clear();
    });
  }

  Future<void> _togglePacked(String docId, bool packed) async {
    try {
      await _firestoreUpdate.updateField('packing_items', docId, 'packed', !packed);
      setState(() {
        _result = 'Item status updated!';
      });
      if (mounted) _loadItems();
    } catch (e) {
      setState(() {
        _result = 'Error updating status: $e';
      });
    }
  }

  Future<void> _deleteItem(String docId) async {
    try {
      await _firestoreUpdate.deleteDocument('packing_items', docId);
      setState(() {
        _result = 'Item deleted successfully!';
      });
      if (mounted) _loadItems();
    } catch (e) {
      setState(() {
        _result = 'Error deleting item: $e';
      });
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Packing Checklist - Edit Items'),
        backgroundColor: Theme.of(context).colorScheme.inversePrimary,
      ),
      body: Column(
        children: [
          Padding(
            padding: const EdgeInsets.all(16.0),
            child: Column(
              children: [
                TextField(
                  controller: _searchController,
                  decoration: const InputDecoration(
                    hintText: 'Search items to edit...',
                    prefixIcon: Icon(Icons.search),
                    border: OutlineInputBorder(),
                  ),
                ),
                const SizedBox(height: 16),
                Text(
                  _result,
                  style: const TextStyle(fontSize: 16),
                  textAlign: TextAlign.center,
                ),
              ],
            ),
          ),
          Expanded(
            child: _items.isEmpty && !_isSearching
              ? const Center(
                  child: Column(
                    mainAxisAlignment: MainAxisAlignment.center,
                    children: [
                      Icon(Icons.edit_off, size: 64, color: Colors.grey),
                      SizedBox(height: 16),
                      Text(
                        'No items to edit',
                        style: TextStyle(fontSize: 18, color: Colors.grey),
                      ),
                      SizedBox(height: 8),
                      Text(
                        'Add some items first to edit them',
                        style: TextStyle(fontSize: 14, color: Colors.grey),
                        textAlign: TextAlign.center,
                      ),
                    ],
                  ),
                )
              : ListView.builder(
                  itemCount: _isSearching ? _filteredItems.length : _items.length,
                  itemBuilder: (context, index) {
                    final item = _isSearching ? _filteredItems[index] : _items[index];
                    final isEditing = _editingId == item['id'];

                    return isEditing
                      ? Padding(
                          padding: const EdgeInsets.symmetric(horizontal: 16.0, vertical: 8.0),
                          child: Row(
                            children: [
                              Expanded(
                                child: TextField(
                                  controller: _editController,
                                  decoration: const InputDecoration(
                                    border: OutlineInputBorder(),
                                  ),
                                ),
                              ),
                              IconButton(
                                icon: const Icon(Icons.check),
                                onPressed: _saveEdit,
                              ),
                              IconButton(
                                icon: const Icon(Icons.cancel),
                                onPressed: _cancelEdit,
                              ),
                            ],
                          ),
                        )
                      : CheckboxListTile(
                          title: Text(item['name'] ?? 'Unnamed item'),
                          value: item['packed'] ?? false,
                          onChanged: (bool? value) {
                            if (value != null) {
                              _togglePacked(item['id'], item['packed']);
                            }
                          },
                          secondary: Row(
                            mainAxisSize: MainAxisSize.min,
                            children: [
                              IconButton(
                                icon: const Icon(Icons.edit),
                                onPressed: () => _startEditing(item['id'], item['name']),
                              ),
                              IconButton(
                                icon: const Icon(Icons.delete),
                                onPressed: () => _deleteItem(item['id']),
                              ),
                            ],
                          ),
                        );
                  },
                ),
          ),
        ],
      ),
    );
  }
}
