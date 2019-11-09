import React from 'react';
import {
  Image,
  ScrollView,
  StyleSheet,
  Text,
  View,
} from 'react-native';

import theme from '../theme';

export default Message = ({ name, mode }) => {
    return (
        <ScrollView
            style={[styles.container, (mode === 'dark' ? theme.darkMode : theme.ligtMode)]}
            contentContainerStyle={styles.contentContainer}>
            <View style={styles.welcomeContainer}>
                <Text
                    style={[
                        styles.codeHighlightText,
                        (mode === 'dark' ? theme.darkText : theme.ligtText),
                    ]}
                >
                    {name}
                </Text>
                <Image
                    source={require('../assets/images/avatar.png')}
                    style={styles.welcomeImage}
                />
            </View>
        </ScrollView>
    );
};

Message.defaultProps = {
    mode: 'light',
};

const styles = StyleSheet.create({
    container: {
      flex: 1,
      backgroundColor: '#fff',
    },
    welcomeContainer: {
        alignItems: 'center',
        marginTop: 10,
        marginBottom: 20,
    },
    contentContainer: {
        paddingTop: 30,
    },
    welcomeImage: {
        width: 152,
        height: 152,
        resizeMode: 'contain',
        marginTop: 3,
        marginLeft: -10,
    },
    codeHighlightText: {
        margin: 32,
        fontSize: 48,
    },
});
