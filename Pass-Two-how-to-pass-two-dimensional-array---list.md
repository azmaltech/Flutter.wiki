import 'package:flutter/material.dart';

void main() {

  runApp(MyApp());

}

class MyApp extends StatelessWidget {

  final List<List<String>> gridData = [

    ['Item 1', 'Item 2', 'Item 3'],
    ['Item 4', 'Item 5', 'Item 6'],
    ['Item 7', 'Item 8', 'Item 9'],
  ];

  @override
  Widget build(BuildContext context) {

    return MaterialApp(
      title: 'ListView in GridView Example',
      home: Scaffold(
        appBar: AppBar(
          title: Text('ListView in GridView'),
        ),
        body: GridView.builder(
          itemCount: gridData.length,
          gridDelegate: SliverGridDelegateWithFixedCrossAxisCount(
            crossAxisCount: 2,
          ),
          itemBuilder: (context, index) {
            return ListView.builder(
              shrinkWrap: true,
              physics: ClampingScrollPhysics(),
              itemCount: gridData[index].length,
              itemBuilder: (context, subIndex) {
                return ListTile(
                  title: Text(gridData[index][subIndex]),
                );
              },
            );
          },
        ),
      ),
    );
  }
}
